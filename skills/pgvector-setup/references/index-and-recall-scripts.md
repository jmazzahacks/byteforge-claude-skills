# Index build and recall scripts

Substitute `{PROJECT_NAME}`, `{project_name}`, `{VECTOR_TYPE}`, `{OPCLASS}` and
`{DISTANCE_OPERATOR}`. Both scripts read the same `{PROJECT_NAME}_DB_*`
variables as the app. Point `{PROJECT_NAME}_DB_HOST` and `_PORT` at a **direct**
connection: session settings and advisory locks do not survive a
transaction-mode pooler.

## `dev_scripts/build_vector_index.py`

```python
#!/usr/bin/env python
"""Build or rebuild the HNSW index for {PROJECT_NAME} without blocking writes.

Usage:
  python dev_scripts/build_vector_index.py --maintenance-work-mem 2GB
  python dev_scripts/build_vector_index.py --rebuild --ef-construction 128
"""

import argparse
import os
import sys
from dataclasses import dataclass
from typing import List, Optional

import psycopg2
from dotenv import load_dotenv
from psycopg2 import sql
from psycopg2.extensions import connection as Connection
from psycopg2.extras import RealDictCursor


TABLE = "document_chunks"


@dataclass
class IndexState:
    name: str
    is_valid: bool
    options: List[str]
    size: str


def connect() -> Connection:
    password = os.environ.get("{PROJECT_NAME}_DB_PASSWORD")
    if not password:
        print("Error: {PROJECT_NAME}_DB_PASSWORD environment variable is required")
        sys.exit(1)
    conn = psycopg2.connect(
        host=os.environ.get("{PROJECT_NAME}_DB_HOST", "localhost"),
        port=os.environ.get("{PROJECT_NAME}_DB_PORT", "5432"),
        database=os.environ.get("{PROJECT_NAME}_DB_NAME", "{project_name}"),
        user=os.environ.get("{PROJECT_NAME}_DB_USER", "{project_name}"),
        password=password,
        cursor_factory=RealDictCursor,
    )
    # CREATE INDEX CONCURRENTLY cannot run inside a transaction block.
    conn.autocommit = True
    return conn


def get_index_state(conn: Connection, name: str) -> Optional[IndexState]:
    with conn.cursor() as cursor:
        cursor.execute(
            """
            SELECT c.relname AS name, i.indisvalid AS is_valid,
                   coalesce(c.reloptions, '{}') AS options,
                   pg_size_pretty(pg_relation_size(c.oid)) AS size
            FROM pg_class c
            JOIN pg_index i ON i.indexrelid = c.oid
            WHERE c.oid = to_regclass(%s)
            """,
            (name,),
        )
        row = cursor.fetchone()
    if row is None:
        return None
    return IndexState(**row)


def drop_index(conn: Connection, name: str) -> None:
    with conn.cursor() as cursor:
        cursor.execute(
            sql.SQL("DROP INDEX CONCURRENTLY IF EXISTS {}").format(sql.Identifier(name))
        )


def drop_rebuild_leftovers(conn: Connection, name: str) -> None:
    """Drop invalid name_ccnew / name_ccold indexes left by a failed rebuild."""
    with conn.cursor() as cursor:
        cursor.execute(
            """
            SELECT c.relname AS name
            FROM pg_class c
            JOIN pg_index i ON i.indexrelid = c.oid
            WHERE i.indrelid = to_regclass(%s)
              AND NOT i.indisvalid
              AND left(c.relname, length(%s)) = %s
              AND substr(c.relname, length(%s) + 1) ~ '^_cc(new|old)[0-9]*$'
            """,
            (TABLE, name, name, name),
        )
        leftovers = [row["name"] for row in cursor.fetchall()]
    for leftover in leftovers:
        print(f"Dropping leftover invalid index {leftover}...")
        drop_index(conn, leftover)


def create_index(conn: Connection, name: str, args: argparse.Namespace) -> None:
    statement = sql.SQL(
        "CREATE INDEX CONCURRENTLY {} ON {} USING hnsw ({} {}) "
        "WITH (m = {}, ef_construction = {})"
    ).format(
        sql.Identifier(name),
        sql.Identifier(TABLE),
        sql.Identifier(args.column),
        sql.Identifier(args.opclass),
        sql.Literal(args.m),
        sql.Literal(args.ef_construction),
    )
    with conn.cursor() as cursor:
        cursor.execute(statement)


def rebuild_index(conn: Connection, name: str, args: argparse.Namespace) -> None:
    """Rebuild in place. The old index keeps serving queries until the swap."""
    with conn.cursor() as cursor:
        cursor.execute(
            sql.SQL("ALTER INDEX {} SET (m = {}, ef_construction = {})").format(
                sql.Identifier(name),
                sql.Literal(args.m),
                sql.Literal(args.ef_construction),
            )
        )
        cursor.execute(
            sql.SQL("REINDEX INDEX CONCURRENTLY {}").format(sql.Identifier(name))
        )


def run(conn: Connection, args: argparse.Namespace) -> None:
    name = f"idx_{TABLE}_{args.column}_hnsw"
    with conn.cursor() as cursor:
        # Without the lock, a second run would mistake an index that is still
        # being built (also marked invalid) for a failed one and drop it.
        cursor.execute("SELECT pg_try_advisory_lock(hashtext(%s)) AS locked", (name,))
        if not cursor.fetchone()["locked"]:
            print(f"Error: another build of {name} is running")
            sys.exit(1)
        cursor.execute("SET statement_timeout = 0")
        cursor.execute("SET maintenance_work_mem = %s", (args.maintenance_work_mem,))
        cursor.execute("SET max_parallel_maintenance_workers = %s", (args.workers,))

    drop_rebuild_leftovers(conn, name)
    state = get_index_state(conn, name)
    if state is not None and not state.is_valid:
        print(f"Dropping invalid index {name} from an interrupted build...")
        drop_index(conn, name)
        state = None

    if state is None:
        print(f"Building {name}...")
        create_index(conn, name, args)
    elif args.rebuild:
        print(f"Rebuilding {name}...")
        rebuild_index(conn, name, args)
    else:
        print(f"✓ {name} already exists ({state.size}, {state.options}); use --rebuild to rebuild")
        return

    with conn.cursor() as cursor:
        cursor.execute(sql.SQL("ANALYZE {}").format(sql.Identifier(TABLE)))
    for notice in conn.notices:
        print(notice.strip())
    state = get_index_state(conn, name)
    if state is None or not state.is_valid:
        print(f"Error: {name} is missing or invalid after the build")
        sys.exit(1)
    print(f"✓ {name} ready ({state.size}, {state.options})")


def main() -> None:
    load_dotenv()
    parser = argparse.ArgumentParser(description="Build the {PROJECT_NAME} vector index")
    parser.add_argument("--column", default="embedding")
    parser.add_argument("--opclass", default="{OPCLASS}")
    parser.add_argument("--m", type=int, default=16)
    parser.add_argument("--ef-construction", type=int, default=64)
    parser.add_argument("--maintenance-work-mem", default="1GB")
    parser.add_argument("--workers", type=int, default=2)
    parser.add_argument("--rebuild", action="store_true")
    args = parser.parse_args()

    conn = connect()
    try:
        run(conn, args)
    except psycopg2.Error as e:
        print(f"Error: {e}")
        sys.exit(1)
    finally:
        conn.close()


if __name__ == "__main__":
    main()
```

Watch a long build from another session:

```sql
SELECT phase, round(100.0 * blocks_done / nullif(blocks_total, 0), 1) AS percent
FROM pg_stat_progress_create_index;
```

## `dev_scripts/check_vector_recall.py`

```python
#!/usr/bin/env python
"""Compare approximate vector search with exact search for {PROJECT_NAME}.

Exact queries scan the whole table. Run this against a replica or a copy
rather than a busy primary.

Usage:
  python dev_scripts/check_vector_recall.py --values 40,100,200 --min-recall 0.95
  python dev_scripts/check_vector_recall.py --source guide
  python dev_scripts/check_vector_recall.py --queries-file queries.jsonl

--queries-file takes one JSON array of numbers per line.
"""

import argparse
import json
import os
import statistics
import sys
import time
from dataclasses import dataclass
from typing import Any, Dict, List, Optional, Set

import psycopg2
from dotenv import load_dotenv
from psycopg2 import sql
from psycopg2.extensions import connection as Connection
from psycopg2.extensions import cursor as Cursor
from psycopg2.extras import RealDictCursor


TABLE = "document_chunks"
DISTANCE_TOLERANCE = 1e-6


@dataclass
class SearchResult:
    distances: List[float]
    elapsed_ms: float


@dataclass
class SettingReport:
    value: int
    recall: float
    median_ms: float
    slowest_ms: float
    short_results: int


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


def load_queries(conn: Connection, args: argparse.Namespace) -> List[str]:
    if args.queries_file:
        queries = []
        with open(args.queries_file, "r", encoding="utf-8") as handle:
            for line in handle:
                if line.strip():
                    queries.append(json.dumps(json.loads(line)))
        return queries[:args.samples]
    statement = sql.SQL(
        """
        SELECT {column}::text AS query FROM {table}
        WHERE id IN (
            SELECT id FROM {table}
            WHERE {column} IS NOT NULL AND (%(source)s::text IS NULL OR source = %(source)s)
            ORDER BY random() LIMIT %(samples)s
        )
        """
    ).format(column=sql.Identifier(args.column), table=sql.Identifier(TABLE))
    with conn.cursor() as cursor:
        cursor.execute(statement, {"source": args.source, "samples": args.samples})
        queries = [row["query"] for row in cursor.fetchall()]
    conn.rollback()
    return queries


def build_search(args: argparse.Namespace) -> sql.Composed:
    source_filter = sql.SQL("")
    if args.source is not None:
        source_filter = sql.SQL("WHERE source = %(source)s")
    return sql.SQL(
        "SELECT {column} {DISTANCE_OPERATOR} %(query)s::{vector_type} AS distance "
        "FROM {table} {source_filter} ORDER BY distance LIMIT %(k)s"
    ).format(
        column=sql.Identifier(args.column),
        vector_type=sql.Identifier(args.vector_type),
        table=sql.Identifier(TABLE),
        source_filter=source_filter,
    )


def configure(cursor: Cursor, args: argparse.Namespace, value: Optional[int]) -> None:
    """Apply settings to the current transaction. value=None means exact search."""
    if value is None:
        # Vector indexes support only plain index scans, so this rules them out
        # while still allowing a bitmap scan on the filter column.
        cursor.execute("SET LOCAL enable_indexscan = off")
        return
    cursor.execute(
        sql.SQL("SET LOCAL {} = %s").format(sql.Identifier(*args.setting.split("."))),
        (value,),
    )
    if args.setting == "hnsw.ef_search":
        cursor.execute("SET LOCAL hnsw.iterative_scan = strict_order")
    else:
        cursor.execute("SET LOCAL ivfflat.iterative_scan = relaxed_order")


def run_search(
    conn: Connection, args: argparse.Namespace, query: str, value: Optional[int]
) -> SearchResult:
    with conn.cursor() as cursor:
        configure(cursor, args, value)
        started = time.perf_counter()
        cursor.execute(
            build_search(args), {"query": query, "source": args.source, "k": args.k}
        )
        distances = [row["distance"] for row in cursor.fetchall()]
        elapsed_ms = (time.perf_counter() - started) * 1000
    conn.rollback()
    return SearchResult(distances=distances, elapsed_ms=elapsed_ms)


def collect_index_names(plan: Dict[str, Any]) -> Set[str]:
    names = set()
    if "Index Name" in plan:
        names.add(plan["Index Name"])
    for child in plan.get("Plans", []):
        names |= collect_index_names(child)
    return names


def uses_vector_index(
    conn: Connection, args: argparse.Namespace, query: str, value: int
) -> bool:
    with conn.cursor() as cursor:
        configure(cursor, args, value)
        cursor.execute(
            sql.SQL("EXPLAIN (FORMAT JSON) ") + build_search(args),
            {"query": query, "source": args.source, "k": args.k},
        )
        names = collect_index_names(cursor.fetchone()["QUERY PLAN"][0]["Plan"])
        cursor.execute(
            """
            SELECT 1 FROM pg_class c JOIN pg_am a ON a.oid = c.relam
            WHERE a.amname IN ('hnsw', 'ivfflat') AND c.relname = ANY(%s)
            """,
            (list(names),),
        )
        found = cursor.fetchone() is not None
    conn.rollback()
    return found


def recall_of(approximate: SearchResult, exact: SearchResult) -> float:
    """Share of the exact top k that was found, counting ties as correct."""
    if not exact.distances:
        return 1.0
    cutoff = exact.distances[-1] + DISTANCE_TOLERANCE
    found = 0
    for distance in approximate.distances:
        if distance <= cutoff:
            found += 1
    return min(found / len(exact.distances), 1.0)


def evaluate(
    conn: Connection,
    args: argparse.Namespace,
    queries: List[str],
    exact: List[SearchResult],
    value: int,
) -> SettingReport:
    recalls = []
    timings = []
    short_results = 0
    for query, truth in zip(queries, exact):
        result = run_search(conn, args, query, value)
        recalls.append(recall_of(result, truth))
        timings.append(result.elapsed_ms)
        if len(result.distances) < len(truth.distances):
            short_results += 1
    return SettingReport(
        value=value,
        recall=statistics.mean(recalls),
        median_ms=statistics.median(timings),
        slowest_ms=max(timings),
        short_results=short_results,
    )


def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="Measure {PROJECT_NAME} vector recall")
    parser.add_argument("--k", type=int, default=10)
    parser.add_argument("--samples", type=int, default=50)
    parser.add_argument("--setting", default="hnsw.ef_search",
                        choices=["hnsw.ef_search", "ivfflat.probes"])
    parser.add_argument("--values", default="40,100,200",
                        help="comma-separated values of --setting to compare")
    parser.add_argument("--source", help="measure searches filtered to this source")
    parser.add_argument("--queries-file", help="JSON Lines file of query embeddings")
    parser.add_argument("--column", default="embedding")
    parser.add_argument("--vector-type", default="{VECTOR_TYPE}",
                        choices=["vector", "halfvec"])
    parser.add_argument("--min-recall", type=float,
                        help="exit 1 unless some value reaches this recall")
    return parser.parse_args()


def main() -> None:
    load_dotenv()
    args = parse_args()
    values = [int(value) for value in args.values.split(",")]
    conn = connect()
    try:
        queries = load_queries(conn, args)
        if not queries:
            print("Error: no query vectors found")
            sys.exit(1)
        usable = []
        for value in values:
            if uses_vector_index(conn, args, queries[0], value):
                usable.append(value)
            else:
                print(f"Skipping {args.setting} = {value}: the planner prefers exact search")
        if not usable:
            print("Error: no tested value uses a vector index, so recall would be a meaningless 100%.")
            print("Either exact search is cheaper here (small table or selective filter)")
            print("or the index is missing or does not match the operator.")
            sys.exit(1)
        exact = [run_search(conn, args, query, None) for query in queries]
        exact_ms = statistics.median([result.elapsed_ms for result in exact])
        print(f"{len(queries)} queries, k={args.k}, exact search median {exact_ms:.1f} ms")
        print(f"{args.setting:>16} {'recall':>8} {'median ms':>10} {'slowest ms':>11} {'short':>6}")
        best = 0.0
        for value in usable:
            report = evaluate(conn, args, queries, exact, value)
            best = max(best, report.recall)
            print(f"{report.value:>16} {report.recall:>8.3f} {report.median_ms:>10.1f} "
                  f"{report.slowest_ms:>11.1f} {report.short_results:>6}")
    finally:
        conn.close()
    if args.min_recall is not None and best < args.min_recall:
        print(f"Error: best recall {best:.3f} is below {args.min_recall}")
        sys.exit(1)


if __name__ == "__main__":
    main()
```

## Reading the output

- **short** counts queries that returned fewer rows than exact search. Anything
  above 0 points at filtering or `hnsw.max_scan_tuples`, not at `ef_search`.
- Sampled stored vectors find themselves, which flatters the result slightly.
  Prefer `--queries-file` with real query embeddings for a final decision.
- Timings include the round trip and depend on what is cached. Compare values
  with each other, not with another machine's numbers.
- 50 queries give a rough figure. Use several hundred before trusting a
  difference of a percentage point or two.
