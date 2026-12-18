# Changing the embedding model

Vectors from different models are not comparable, **even with the same number of
dimensions**. Overwriting embeddings in place means that, until the last row is
done, every search compares two unrelated spaces and returns plausible nonsense.

Instead, add a second column, fill it while the old one serves traffic, compare,
then switch. It costs extra storage for a while, and gives a working rollback.

The example moves to a 768-dimension model. Use your own names, type and size.

## 1. Add the new columns

Adding a nullable column only changes the catalog and is fast:

```sql
ALTER TABLE document_chunks ADD COLUMN IF NOT EXISTS embedding_v2 vector(768);
ALTER TABLE document_chunks ADD COLUMN IF NOT EXISTS embedding_v2_model TEXT;
```

It still needs a brief exclusive lock. On a busy table set `lock_timeout` first,
so it fails quickly instead of queueing behind a long query and blocking others.

## 2. Write both

Deploy a version of `save_document` that embeds new and changed chunks with both
models and writes all four columns. Do this **before** the backfill, or chunks
changed during it keep stale v2 embeddings.

## 3. Backfill in batches

Create `dev_scripts/backfill_embeddings.py`. Implement `embed_texts` with the
project's embedding client. It is safe to stop and restart:

```python
#!/usr/bin/env python
"""Fill embedding_v2 for existing {PROJECT_NAME} chunks in small batches."""

import os
import sys
import time
from dataclasses import dataclass
from typing import List

import psycopg2
from dotenv import load_dotenv
from psycopg2.extensions import connection as Connection
from psycopg2.extras import RealDictCursor, execute_values


NEW_MODEL = "{NEW_EMBEDDING_MODEL}"
BATCH_SIZE = 100
PAUSE_SECONDS = 0.1


@dataclass
class PendingChunk:
    id: str
    content: str


def embed_texts(texts: List[str]) -> List[List[float]]:
    """Return one embedding per text, in order, from NEW_MODEL."""
    raise NotImplementedError("Call the project's embedding client here")


def connect() -> Connection:
    password = os.environ.get("{PROJECT_NAME}_DB_PASSWORD")
    if not password:
        print("Error: {PROJECT_NAME}_DB_PASSWORD environment variable is required")
        sys.exit(1)
    return psycopg2.connect(
        host=os.environ.get("{PROJECT_NAME}_DB_HOST", "localhost"),
        port=os.environ.get("{PROJECT_NAME}_DB_PORT", "5432"),
        database=os.environ.get("{PROJECT_NAME}_DB_NAME", "{project_name}"),
        user=os.environ.get("{PROJECT_NAME}_DB_USER", "{project_name}"),
        password=password,
        cursor_factory=RealDictCursor,
    )


def fetch_pending(conn: Connection, after_id: str) -> List[PendingChunk]:
    with conn.cursor() as cursor:
        cursor.execute(
            """
            SELECT id, content FROM document_chunks
            WHERE id > %s::uuid AND embedding_v2 IS NULL
            ORDER BY id LIMIT %s
            """,
            (after_id, BATCH_SIZE),
        )
        rows = cursor.fetchall()
    # End the transaction: the embedding call must not run inside one.
    conn.rollback()
    return [PendingChunk(id=str(row["id"]), content=row["content"]) for row in rows]


def store_batch(
    conn: Connection, chunks: List[PendingChunk], embeddings: List[List[float]]
) -> int:
    if len(embeddings) != len(chunks):
        raise ValueError(f"Got {len(embeddings)} embeddings for {len(chunks)} chunks")
    rows = []
    for chunk, embedding in zip(chunks, embeddings):
        literal = "[" + ",".join(map(repr, map(float, embedding))) + "]"
        rows.append((chunk.id, chunk.content, literal, NEW_MODEL))
    with conn.cursor() as cursor:
        # Matching on content skips chunks edited since they were read. The
        # app's dual write has already embedded those.
        execute_values(
            cursor,
            """
            UPDATE document_chunks AS c
            SET embedding_v2 = v.embedding, embedding_v2_model = v.model
            FROM (VALUES %s) AS v (id, content, embedding, model)
            WHERE c.id = v.id AND c.content = v.content AND c.embedding_v2 IS NULL
            """,
            rows,
            template="(%s::uuid, %s, %s::vector(768), %s)",
            page_size=BATCH_SIZE,
        )
        updated = cursor.rowcount
    conn.commit()
    return updated


def main() -> None:
    load_dotenv()
    conn = connect()
    last_id = "00000000-0000-0000-0000-000000000000"
    total = 0
    try:
        while True:
            chunks = fetch_pending(conn, last_id)
            if not chunks:
                break
            embeddings = embed_texts([chunk.content for chunk in chunks])
            total += store_batch(conn, chunks, embeddings)
            last_id = chunks[-1].id
            print(f"{total} chunks updated")
            time.sleep(PAUSE_SECONDS)
    finally:
        conn.close()
    print(f"✓ Backfill pass complete, {total} chunks updated")


if __name__ == "__main__":
    main()
```

Confirm nothing is left. Re-run the script until this returns 0:

```sql
SELECT count(*) FROM document_chunks
WHERE embedding_v2 IS NULL OR embedding_v2_model IS DISTINCT FROM '{NEW_EMBEDDING_MODEL}';
```

Before a paid backfill, estimate its cost from `sum(token_count)` and confirm it
with the user.

## 4. Build the index and compare

The index and recall scripts take the column as an argument:

```bash
source bin/activate && python dev_scripts/build_vector_index.py --column embedding_v2 --opclass vector_cosine_ops
source bin/activate && python dev_scripts/check_vector_recall.py --column embedding_v2 --vector-type vector --min-recall 0.95
```

Recall only shows that the new index is sound. Whether the new **model** is
better is a separate question: run a fixed set of real queries through both
columns and judge which results are more useful. Recalibrate `max_distance`.
The old cutoff means nothing for the new model.

## 5. Switch reads, then clean up

Deploy `vector_store.py` with the new column, model name, dimensions and model
column. Embed queries with the new model **in the same release**. Keep writing
both columns until you are sure, so rolling back is just a redeploy.

Once you are sure, make the new columns mandatory and the old ones optional.
Without the second part, inserts fail as soon as the app stops writing the old
columns:

```sql
ALTER TABLE document_chunks DROP CONSTRAINT IF EXISTS embedding_v2_present;
ALTER TABLE document_chunks ADD CONSTRAINT embedding_v2_present
    CHECK (embedding_v2 IS NOT NULL AND embedding_v2_model IS NOT NULL) NOT VALID;
ALTER TABLE document_chunks VALIDATE CONSTRAINT embedding_v2_present;

ALTER TABLE document_chunks
    ALTER COLUMN embedding DROP NOT NULL,
    ALTER COLUMN embedding_model DROP NOT NULL;
```

Deploy the version that no longer writes the old columns. Then **confirm with
the user** before dropping them, because that removes the rollback path:

```sql
ALTER TABLE document_chunks
    DROP COLUMN IF EXISTS embedding,
    DROP COLUMN IF EXISTS embedding_model;
```

Dropping the column drops its index. The stored vectors free up only as rows are
rewritten; reclaiming the space at once needs `VACUUM FULL` (exclusive lock) or
a tool such as `pg_repack`.

Update `database/schema.sql` to the final shape for new installs. Keep the
`_v2` name rather than renaming: code from the previous release would otherwise
read the new vectors as if they were the old ones.
