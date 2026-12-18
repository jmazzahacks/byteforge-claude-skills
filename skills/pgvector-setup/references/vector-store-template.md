# Vector store template

Create `src/{project_name}/vector_store.py`. Substitute:

| Placeholder | Example |
|---|---|
| `{project_name}` | `myapp` |
| `{EMBEDDING_MODEL}` | the exact model name sent to the embedding API |
| `{EMBEDDING_DIM}` | `1536` |
| `{VECTOR_TYPE}` | `vector` or `halfvec` |
| `{DISTANCE_OPERATOR}` | `<=>` |

The import matches the driver path used by `postgres-setup` and
`flask-smorest-api`. Change it if the project keeps `database.py` elsewhere.

```python
"""Store document chunks with embeddings and search them with pgvector."""

import math
import time
from dataclasses import dataclass, field
from typing import Any, Dict, List, Optional

from psycopg2.extras import Json, execute_values

from src.{project_name}.database import Database


EMBEDDING_MODEL = "{EMBEDDING_MODEL}"
EMBEDDING_DIM = {EMBEDDING_DIM}
DEFAULT_EF_SEARCH = 100
MAX_EF_SEARCH = 1000  # pgvector's upper bound for hnsw.ef_search


@dataclass
class DocumentInput:
    source: str
    external_id: str
    title: Optional[str] = None
    metadata: Dict[str, Any] = field(default_factory=dict)


@dataclass
class ChunkInput:
    content: str
    embedding: List[float]
    token_count: Optional[int] = None


@dataclass
class SearchRequest:
    embedding: List[float]
    limit: int = 10
    source: Optional[str] = None
    max_distance: Optional[float] = None
    ef_search: int = DEFAULT_EF_SEARCH


@dataclass
class ChunkMatch:
    chunk_id: str
    document_id: str
    chunk_index: int
    content: str
    token_count: Optional[int]
    source: str
    external_id: str
    title: Optional[str]
    metadata: Dict[str, Any]
    distance: float

    @classmethod
    def from_row(cls, row: Dict[str, Any]) -> "ChunkMatch":
        return cls(
            chunk_id=str(row["chunk_id"]),
            document_id=str(row["document_id"]),
            chunk_index=row["chunk_index"],
            content=row["content"],
            token_count=row["token_count"],
            source=row["source"],
            external_id=row["external_id"],
            title=row["title"],
            metadata=row["metadata"],
            distance=row["distance"],
        )


def to_vector_literal(embedding: List[float]) -> str:
    """Validate an embedding and format it as pgvector text input."""
    if len(embedding) != EMBEDDING_DIM:
        raise ValueError(
            f"Expected {EMBEDDING_DIM} dimensions, got {len(embedding)}"
        )
    values: List[float] = []
    for value in embedding:
        number = float(value)
        if not math.isfinite(number):
            raise ValueError("Embedding contains NaN or infinity")
        values.append(number)
    if not any(values):
        # Cosine distance to a zero vector is NaN, and zero vectors are left
        # out of cosine indexes. They normally mean the embedding call failed.
        raise ValueError("Embedding is all zeros")
    return "[" + ",".join(map(repr, values)) + "]"


class VectorStore:
    def __init__(self, database: Database) -> None:
        self.database = database

    def save_document(
        self, document: DocumentInput, chunks: List[ChunkInput]
    ) -> str:
        """Insert or replace a document and all its chunks atomically.

        Compute embeddings before calling this: an API call inside the
        transaction would hold a connection and row locks while it waits.
        """
        now = int(time.time())
        literals = [to_vector_literal(chunk.embedding) for chunk in chunks]

        with self.database.get_cursor() as cursor:
            cursor.execute(
                """
                INSERT INTO documents (source, external_id, title, metadata, created_at)
                VALUES (%s, %s, %s, %s, %s)
                ON CONFLICT (source, external_id) DO UPDATE
                SET title = EXCLUDED.title,
                    metadata = EXCLUDED.metadata,
                    updated_at = EXCLUDED.created_at
                RETURNING id
                """,
                (
                    document.source,
                    document.external_id,
                    document.title,
                    Json(document.metadata),
                    now,
                ),
            )
            document_id = str(cursor.fetchone()["id"])

            rows = []
            for index, chunk in enumerate(chunks):
                rows.append((
                    document_id,
                    document.source,
                    index,
                    chunk.content,
                    chunk.token_count,
                    literals[index],
                    EMBEDDING_MODEL,
                    now,
                ))
            if rows:
                # The WHERE clause skips unchanged chunks. Every rewritten row
                # adds dead entries to the vector index.
                execute_values(
                    cursor,
                    """
                    INSERT INTO document_chunks AS current
                        (document_id, source, chunk_index, content, token_count,
                         embedding, embedding_model, created_at)
                    VALUES %s
                    ON CONFLICT (document_id, chunk_index) DO UPDATE
                    SET content = EXCLUDED.content,
                        token_count = EXCLUDED.token_count,
                        embedding = EXCLUDED.embedding,
                        embedding_model = EXCLUDED.embedding_model,
                        updated_at = EXCLUDED.created_at
                    WHERE (current.content, current.token_count,
                           current.embedding, current.embedding_model)
                        IS DISTINCT FROM
                          (EXCLUDED.content, EXCLUDED.token_count,
                           EXCLUDED.embedding, EXCLUDED.embedding_model)
                    """,
                    rows,
                    template=(
                        "(%s, %s, %s, %s, %s, "
                        "%s::{VECTOR_TYPE}({EMBEDDING_DIM}), %s, %s)"
                    ),
                )
            # Remove leftovers when the document now has fewer chunks.
            cursor.execute(
                "DELETE FROM document_chunks WHERE document_id = %s AND chunk_index >= %s",
                (document_id, len(chunks)),
            )
        return document_id

    def search(self, request: SearchRequest) -> List[ChunkMatch]:
        """Return the nearest chunks, closest first."""
        if request.limit < 1:
            raise ValueError("limit must be at least 1")
        ef_search = min(max(request.ef_search, request.limit), MAX_EF_SEARCH)
        params: Dict[str, Any] = {
            "query": to_vector_literal(request.embedding),
            "model": EMBEDDING_MODEL,
            "limit": request.limit,
            "max_distance": request.max_distance,
        }
        source_filter = ""
        if request.source is not None:
            source_filter = "AND source = %(source)s"
            params["source"] = request.source

        with self.database.get_cursor(commit=False) as cursor:
            # SET LOCAL lasts until the end of this transaction, so it is safe
            # behind a transaction-mode pooler.
            cursor.execute("SET LOCAL hnsw.ef_search = %s", (ef_search,))
            # Default from pgvector 1.0; must be set explicitly on 0.8.
            cursor.execute("SET LOCAL hnsw.iterative_scan = strict_order")
            # source_filter is one of two constants above, never user input.
            cursor.execute(
                f"""
                WITH nearest AS MATERIALIZED (
                    SELECT id, document_id, chunk_index, content, token_count, source,
                           embedding {DISTANCE_OPERATOR} %(query)s::{VECTOR_TYPE}({EMBEDDING_DIM}) AS distance
                    FROM document_chunks
                    WHERE embedding_model = %(model)s {source_filter}
                    ORDER BY distance
                    LIMIT %(limit)s
                )
                SELECT nearest.id AS chunk_id, nearest.document_id,
                       nearest.chunk_index, nearest.content, nearest.token_count,
                       nearest.source, documents.external_id, documents.title,
                       documents.metadata, nearest.distance
                FROM nearest
                JOIN documents ON documents.id = nearest.document_id
                WHERE %(max_distance)s::float8 IS NULL
                   OR nearest.distance <= %(max_distance)s::float8
                ORDER BY nearest.distance
                """,
                params,
            )
            rows = cursor.fetchall()
        return [ChunkMatch.from_row(dict(row)) for row in rows]
```

**Substitution note**: `{source_filter}` is a real Python f-string field. Leave
it alone. Every placeholder in the table above must be replaced.

## Usage

```python
store = VectorStore(db)

store.save_document(
    DocumentInput(source="guide", external_id="getting-started", title="Getting started"),
    [ChunkInput(content=text, embedding=vector, token_count=tokens)],
)

matches = store.search(SearchRequest(embedding=query_vector, limit=10, source="guide"))
```

## Notes

- `distance` is the raw operator result and smaller is closer. For cosine, show
  users `1 - distance`. For inner product, the value is negated.
- `max_distance` can return fewer rows than `limit`, or none. The app must
  handle an empty result rather than pass weak matches on.
- Queries and documents must use the same model. Some models also expect a
  different prefix or input type for queries; check the model's documentation.
- To read embeddings back as Python objects, add `pgvector` to
  `requirements.txt` and call `register_vector(conn)`. From pgvector-python 0.5
  this returns `Vector` objects, not NumPy arrays.
- If the project uses IVFFlat, replace both `SET LOCAL` lines with
  `SET LOCAL ivfflat.probes = %s`.
