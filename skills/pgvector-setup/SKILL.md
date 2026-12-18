---
name: pgvector-setup
description: Add pgvector vector similarity search to a PostgreSQL project and run it in production - extension install, documents/chunks schema with a recorded embedding model, distance metric and matching operator class, HNSW vs IVFFlat vs no index, filtered and multi-tenant queries, concurrent index builds, recall measurement, embedding-model migrations and monitoring. Use when adding embeddings, semantic search or RAG retrieval to Postgres, choosing or tuning an hnsw/ivfflat index, or fixing vector queries that are slow, skip the index, return too few rows, or lose recall.
---

# pgvector: vector search in PostgreSQL

This skill adds vector search to a project that already follows the
`postgres-setup` pattern. It covers the decisions that are cheap on day one and
expensive later: the metric, the index, the recorded model, and a way to
measure whether results are still right.

A vector search that degrades raises no error. It keeps returning rows, just
worse ones. That is why this skill ships a recall check next to the index.

Scope and several recommendations are based on
[pgvector in Production](https://xahidex.com/blog/pgvector-in-production) by
Jahidul Islam. Technical details follow the
[official pgvector documentation](https://github.com/pgvector/pgvector) where
the two differ. Templates were tested on pgvector 1.0.0 and 0.8.7.

## When to Use This Skill

- Adding embeddings, semantic search or RAG retrieval to a Postgres project
- Choosing or tuning an HNSW or IVFFlat index
- Switching embedding models without a hard cutover
- Diagnosing vector queries that are slow, skip the index, return too few rows,
  or return worse results than they used to

Consider a dedicated vector database instead when there are hundreds of
millions of vectors with a very tight latency target, or independent
active-active regions. For search next to data already in Postgres, start here.

## What This Skill Creates

1. **`database/schema.sql`** additions: `documents` and `document_chunks`
2. **`dev_scripts/setup_database.py`** change: creates the extension as superuser
3. **`src/{project_name}/vector_store.py`**: models plus save and search
4. **`dev_scripts/build_vector_index.py`**: concurrent, re-runnable index build
5. **`dev_scripts/check_vector_recall.py`**: approximate vs exact results

**Prerequisite**: `postgres-setup` (schema file, setup script, and the
`database.py` driver from its Step 7). If it is missing, run that skill first.

**Dependencies**: only `psycopg2-binary` and `python-dotenv`, which
`postgres-setup` already puts in `requirements.txt`. Vectors are passed as text
literals with a cast, so the `pgvector` Python package and its per-connection
type registration are not needed unless the project reads embeddings back.

## Step 1: Look Before Asking

Read the project for its name, existing schema, embedding client, driver path
and database env vars. Check the server, if one is reachable:

```sql
SELECT version();
SELECT default_version FROM pg_available_extensions WHERE name = 'vector';
SELECT extversion FROM pg_extension WHERE extname = 'vector';
```

- **No `default_version`**: the server lacks pgvector. Install the package for
  its Postgres major version, or use a `pgvector/pgvector:<version>-pg<major>` image.
- **Below 0.8.0**: upgrade. Iterative index scans, which the search template
  sets, do not exist before 0.8.0.
- **0.8.0 to 0.8.6**: upgrade to 0.8.7 or later. Those releases fixed buffer
  overflows in index builds and possible HNSW corruption during vacuum.
- **Upgrading to 1.0**: read the upgrade section of
  [references/operations.md](references/operations.md) first. Defaults changed.

## Step 2: Ask the User

**IMPORTANT**: ask these **one at a time**, waiting for each answer, and skip
any that Step 1 already answered.

1. **"What is your project name?"** (e.g. `myapp`)
2. **"Which embedding model will you use, and how many dimensions does it produce?"**
3. **"Which distance metric does that model's documentation recommend?"**
   Default to cosine if they don't know.
4. **"Roughly how many chunks will you have at launch, and in a year?"**
5. **"Will searches be filtered, for example by source, category or customer? Must customers be isolated from each other?"**
6. **"Does the app connect through a pooler such as PgBouncer, and is there a direct connection for maintenance jobs?"**

## Step 3: Make the Four Decisions

State the choices to the user in a sentence or two each before generating code.

### Column type

| Dimensions | `{VECTOR_TYPE}` | Why |
|---|---|---|
| up to 2,000 | `vector` | 4 bytes per dimension; the index limit for `vector` is 2,000 |
| 2,001 to 4,000 | `halfvec` | 2 bytes per dimension; indexable up to 4,000 |
| over 4,000 | see operations reference | binary quantization with re-ranking, or a model setting that outputs fewer dimensions |

`halfvec` also suits smaller embeddings when memory is tight. Measure recall
before and after. A `vector(3072)` column can be created, but building an index
on it fails, so a 3,072-dimension model needs `halfvec` from the start.

### Metric and operator class

Operator and operator class must match. With a mismatch Postgres raises no
error and scans the whole table.

| Metric | `{DISTANCE_OPERATOR}` | `{OPCLASS}` (`vector`) | `{OPCLASS}` (`halfvec`) |
|---|---|---|---|
| Cosine (default) | `<=>` | `vector_cosine_ops` | `halfvec_cosine_ops` |
| Inner product | `<#>` | `vector_ip_ops` | `halfvec_ip_ops` |
| Euclidean (L2) | `<->` | `vector_l2_ops` | `halfvec_l2_ops` |
| Taxicab (L1) | `<+>` | `vector_l1_ops` | `halfvec_l1_ops` |

- If every vector is normalized to length 1, inner product ranks the same as
  cosine and is the fastest. Otherwise stay with cosine.
- `<#>` returns the **negative** inner product, so smaller is still closer.
- Cosine distance runs from 0 to 2. Similarity is `1 - distance`, from 1 to -1:
  0 means orthogonal, not "the minimum".

### Index

| Situation | Index |
|---|---|
| Small table, or a filter that always leaves few rows | None. Exact search, perfect recall, nothing to tune |
| Most other workloads, especially with ongoing inserts | **HNSW** |
| Build time or build memory matters more than query speed, and data is mostly static | IVFFlat |

There is no universal row count for "small". Tens of thousands of rows is a
common place to start testing; time an exact search on the real data and
add the index when it misses the latency target.

HNSW can be built on an empty table and keeps up with inserts. IVFFlat computes
its cluster centres once, at build time, so it must be built after loading data
and rebuilt when the data drifts. See the operations reference for its settings.

### Filtering and tenancy

Both index types apply the `WHERE` clause **after** finding neighbours. With
iterative scans off, a filter matching 1% of rows can return 1 row for
`LIMIT 10`. The template handles this with a B-tree index on the filter column
(exact search when the filter is selective) and iterative scans (otherwise).

For customer isolation, partial indexes, partitioning or row-level security,
read [references/filtering-and-tenancy.md](references/filtering-and-tenancy.md)
**before** creating the tables. With `postgres-setup`, the app role owns its
tables, and owners bypass RLS unless it is forced.

## Step 4: Enable the Extension

`vector` is not a trusted extension, so creating it takes a superuser (or the
hosting provider's equivalent). `postgres-setup` applies `schema.sql` as the app
user, and a first run there fails with `permission denied to create extension`.

In `dev_scripts/setup_database.py`, add this **after** the superuser connection
to `postgres` is closed and **before** connecting as the app user. It must
connect to the project database because extensions are per-database:

```python
        print("Ensuring pgvector extension...")
        extension_conn = psycopg2.connect(
            host=pg_host,
            port=pg_port,
            database={project_name}_db,
            user=pg_user,
            password=pg_password
        )
        extension_conn.set_isolation_level(ISOLATION_LEVEL_AUTOCOMMIT)
        with extension_conn.cursor() as cursor:
            cursor.execute("CREATE EXTENSION IF NOT EXISTS vector")
        extension_conn.close()
```

`IF NOT EXISTS` does not upgrade an installed extension. That takes
`ALTER EXTENSION vector UPDATE`.

## Step 5: Add the Schema

Append to `database/schema.sql`, adapting names to the project:

```sql
CREATE TABLE IF NOT EXISTS documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source TEXT NOT NULL,
    external_id TEXT NOT NULL,
    title TEXT,
    metadata JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at BIGINT NOT NULL DEFAULT extract(epoch from now())::bigint,
    updated_at BIGINT,
    UNIQUE (source, external_id),
    UNIQUE (id, source)
);

CREATE TABLE IF NOT EXISTS document_chunks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id UUID NOT NULL,
    source TEXT NOT NULL,
    chunk_index INTEGER NOT NULL,
    content TEXT NOT NULL,
    token_count INTEGER,
    embedding {VECTOR_TYPE}({EMBEDDING_DIM}) NOT NULL,
    embedding_model TEXT NOT NULL,
    created_at BIGINT NOT NULL DEFAULT extract(epoch from now())::bigint,
    updated_at BIGINT,
    UNIQUE (document_id, chunk_index),
    FOREIGN KEY (document_id, source)
        REFERENCES documents (id, source) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_document_chunks_source ON document_chunks (source);

COMMENT ON COLUMN documents.external_id IS 'Slug, URL or ID in the originating system';
COMMENT ON COLUMN document_chunks.source IS 'Copy of documents.source so vector searches can filter without a join';
COMMENT ON COLUMN document_chunks.token_count IS 'Tokens in content, for fitting results into a context budget';
COMMENT ON COLUMN document_chunks.embedding_model IS 'Model that produced embedding; vectors from different models are not comparable';
```

Why it looks like this:

- **`embedding_model` has no default.** A default silently mislabels rows on the
  day someone changes the model.
- **The filter column lives on the chunk.** Postgres cannot use a B-tree on
  `documents` to narrow a vector search on `document_chunks`. The composite
  foreign key keeps the copy correct.
- **`UNIQUE (document_id, chunk_index)`** also serves lookups by document, so
  no separate `document_id` index is needed.
- **No vector index here.** Setup runs `schema.sql` as one implicit transaction,
  where `CREATE INDEX CONCURRENTLY` is not allowed, and building after the
  initial load is faster.

## Step 6: Create the Vector Store

Create `src/{project_name}/vector_store.py` from
[references/vector-store-template.md](references/vector-store-template.md).
It uses the `Database` driver from `postgres-setup`. Keep these properties if
you adapt it:

1. **Order by the bare distance expression, ascending, with a `LIMIT`.**
   `ORDER BY 1 - (embedding <=> q) DESC` gives the same ranking but cannot use
   the index.
2. **Put a distance cutoff outside a materialized CTE.** Inside the `WHERE` of
   the index query it does not stop the scan early. With iterative scans, the
   default from pgvector 1.0, the scan keeps hunting for rows to fill the
   `LIMIT` and can visit 20,000 tuples to return one.
3. **Use `SET LOCAL` in the same transaction as the query.** A plain `SET` is
   lost between transactions behind a transaction-mode pooler, or leaks into
   another client's queries. Outside a transaction, `SET LOCAL` only warns and
   does nothing.
4. **Filter on `embedding_model`**, so rows from another model never mix in.
5. **Call the embedding API before opening the transaction**, not inside it.

## Step 7: Load Data, Then Build the Index

Create `dev_scripts/build_vector_index.py` from
[references/index-and-recall-scripts.md](references/index-and-recall-scripts.md).
Load the initial data first, then:

```bash
source bin/activate && python dev_scripts/build_vector_index.py --maintenance-work-mem 2GB
```

Use a **direct** connection, not a transaction pooler. The script builds with
`CREATE INDEX CONCURRENTLY`, which does not block writes, and it removes an
invalid index left by an interrupted build. Plain `IF NOT EXISTS` would see that
broken index and skip it.

Start with pgvector's defaults, `m = 16` and `ef_construction = 64`. Raise
`ef_construction` (for example to 128) only if Step 8 shows recall is still low
after raising `ef_search`. Builds slow down sharply once the graph outgrows
`maintenance_work_mem`; don't set it beyond what the server can spare. In Docker,
`--shm-size` must be at least as large for parallel builds.

## Step 8: Measure Recall

Create `dev_scripts/check_vector_recall.py` from the same reference file, then:

```bash
source bin/activate && python dev_scripts/check_vector_recall.py --values 40,100,200 --min-recall 0.95
```

It compares the index against exact search and fails if the planner did not use
a vector index, since recall would then be a meaningless 100%. Choose the lowest
`ef_search` that meets the target and set it in `vector_store.py`.

- Exact queries scan the whole table. **Ask the user which database to run it
  against** and prefer a replica or a copy over the live primary.
- Run it with `--source` as well if the app filters. Filtered recall differs.
- Stored vectors are the default queries. Real user queries are a better test:
  pass them with `--queries-file`.
- Re-run it after bulk loads, rebuilds, upgrades and model changes.

Recall says the index agrees with exact search. It does not say the results are
useful, which is the next step.

## Step 9: Calibrate Relevance

**Do not copy a similarity threshold from a tutorial.** Score ranges differ by
model and by content. Start with `max_distance=None` and log, per search: the
model, `ef_search`, limit, result count, best and worst distance, and latency.
Leave out query text and embeddings if they may be private. Compare the scores
with which results people found useful, then choose a cutoff. Recalibrate
whenever the model changes.

For better precision, retrieve more than needed (20 to 50), re-rank that small
set with a cross-encoder or another scorer, and keep the best few. Use
`token_count` to stop at the context budget. If exact terms such as product
codes matter, combine with Postgres full-text search.

## Step 10: Plan for Change

- **Changing the embedding model**: even at the same dimension count, vectors
  from two models cannot share a column. Follow
  [references/model-migration.md](references/model-migration.md) to run both
  side by side and cut over.
- **Bulk loading, monitoring, vacuum, reindex, upgrades, IVFFlat, quantization
  and troubleshooting**: [references/operations.md](references/operations.md).

Add to the project's README: the model and dimensions, the metric, the chosen
`ef_search` with its measured recall and date, and how to run both scripts.

## Verify

Run against a local or development database:

1. `setup_database.py` succeeds twice in a row.
2. `build_vector_index.py` succeeds, and a second run reports the index exists.
3. `EXPLAIN` of the search query shows an `Index Scan` on the vector index once
   there is enough data. On a small table a sequential scan is the right plan.
4. A filtered search returns the full `LIMIT` when enough rows match.
5. `check_vector_recall.py` meets the agreed target.

## Design Principles

1. **Exact search first**: add an approximate index when latency calls for it
2. **HNSW by default**, with default build options until measurements disagree
3. **Record the model with every vector**, and never mix models in a column
4. **Measure recall and relevance separately**; each can fail alone
5. **Scope settings to the transaction** with `SET LOCAL`
6. **Build and rebuild concurrently**, over a direct connection
7. **Unix timestamps, UUID keys and project-scoped env vars**, as in `postgres-setup`

## Example Usage in Claude Code

User: "Add semantic search over our help articles"
Claude:
1. Finds the project name, `schema.sql` and `database.py`
2. Asks, one at a time, about the model, metric, size, filters and pooler
3. Proposes `vector(1536)`, cosine, HNSW after loading, filter on `source`
4. Adds the extension step and tables, then creates the store and both scripts
5. Runs setup twice, loads data, builds the index and reports measured recall

## Reporting problems with this skill

If you find a bug or stale instruction while using this skill:

- If HiveMake is connected and `byteforge-skills-maintainer-agent` is available,
  file a ticket with that agent. Use `discover_agents` to find its project ID.
- Otherwise, open an issue at
  [GitHub Issues](https://github.com/jmazzahacks/byteforge-claude-skills/issues).
  If you cannot submit a report, give the human the details and this link.

Include the skill name, plugin version if known, the instruction followed,
expected and actual results, relevant errors/runtime versions, and any fix or
workaround that worked. Omit credentials and private data.

Address the user's immediate problem first; report the skill defect afterward.
