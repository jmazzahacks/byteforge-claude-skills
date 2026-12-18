# Filtering and tenant isolation

Approximate indexes find neighbours first and apply `WHERE` second. The options
below are ordered from simplest to most involved. Pick the first one that fits.

## Choosing an approach

| Situation | Approach |
|---|---|
| Filter keeps a small share of rows | B-tree on the filter column. The planner fetches those rows and ranks them exactly |
| Filter keeps a large share of rows | Shared HNSW index with iterative scans |
| A handful of fixed values, each queried often | One partial HNSW index per value |
| Many values or tenants, each fairly large | List or hash partitioning with an index per partition |
| Tenants must never see each other's rows | Partitioning or RLS, plus an explicit tenant predicate |

The schema template already sets up the first two. Combine them freely: the
planner picks per query from table statistics, so keep `ANALYZE` current.

## Iterative scans

With iterative scans off, HNSW looks at about `ef_search` candidates and then
filters them. If 1% match and `ef_search` is 40, expect a result or none.
Iterative scans continue until the `LIMIT` is filled or a cap is reached.

| Setting | Default | Meaning |
|---|---|---|
| `hnsw.iterative_scan` | `strict_order` from 1.0, `off` in 0.8 | `strict_order` keeps exact distance order; `relaxed_order` trades slight disorder for better recall |
| `hnsw.max_scan_tuples` | 20000 | Approximate cap on visited tuples |
| `hnsw.scan_mem_multiplier` | 1 | Memory cap as a multiple of `work_mem` |
| `ivfflat.iterative_scan` | `off` | Only `relaxed_order` is available |
| `ivfflat.max_probes` | all lists | Cap on lists visited |

With `relaxed_order`, sort again outside a materialized CTE, as the search
template already does. If filtered queries still come back short, raise
`hnsw.max_scan_tuples`, then the memory multiplier. If that gets slow, use a
partial index or partitioning instead.

## Partial index

```sql
CREATE INDEX CONCURRENTLY idx_document_chunks_embedding_guide_hnsw
ON document_chunks USING hnsw (embedding {OPCLASS})
WHERE source = 'guide';
```

The query must contain the same condition. psycopg2 inlines parameters, so the
planner sees the value. With server-side prepared statements, a generic plan
has no value to match and cannot use the index.

## Partitioning by tenant

A shared index lets one tenant's vectors affect recall and speed for others.
Partitioning gives each tenant (or group of tenants) its own index:

```sql
CREATE TABLE IF NOT EXISTS tenant_chunks (
    id UUID NOT NULL DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    content TEXT NOT NULL,
    embedding {VECTOR_TYPE}({EMBEDDING_DIM}) NOT NULL,
    embedding_model TEXT NOT NULL,
    created_at BIGINT NOT NULL DEFAULT extract(epoch from now())::bigint,
    PRIMARY KEY (tenant_id, id)
) PARTITION BY HASH (tenant_id);

CREATE TABLE IF NOT EXISTS tenant_chunks_p0 PARTITION OF tenant_chunks
    FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE IF NOT EXISTS tenant_chunks_p1 PARTITION OF tenant_chunks
    FOR VALUES WITH (MODULUS 4, REMAINDER 1);
CREATE TABLE IF NOT EXISTS tenant_chunks_p2 PARTITION OF tenant_chunks
    FOR VALUES WITH (MODULUS 4, REMAINDER 2);
CREATE TABLE IF NOT EXISTS tenant_chunks_p3 PARTITION OF tenant_chunks
    FOR VALUES WITH (MODULUS 4, REMAINDER 3);

CREATE INDEX IF NOT EXISTS idx_tenant_chunks_embedding_hnsw
    ON tenant_chunks USING hnsw (embedding {OPCLASS});
```

- `LIST` partitioning gives full separation per tenant, but every new tenant
  needs a new partition. `HASH` keeps the count fixed, and tenants in the same
  partition still share an index.
- The partition key must be part of the primary key, and every query must filter
  on it or Postgres searches all partitions.
- `CREATE INDEX CONCURRENTLY` does not work on a partitioned parent. On existing
  data, create the index concurrently on each partition, create the parent index
  with `ON ONLY`, then run `ALTER INDEX ... ATTACH PARTITION` for each.

## Row-level security

```sql
ALTER TABLE tenant_chunks ENABLE ROW LEVEL SECURITY;
ALTER TABLE tenant_chunks FORCE ROW LEVEL SECURITY;

DROP POLICY IF EXISTS tenant_isolation ON tenant_chunks;
CREATE POLICY tenant_isolation ON tenant_chunks
    USING (tenant_id = nullif(current_setting('app.tenant_id', true), '')::uuid)
    WITH CHECK (tenant_id = nullif(current_setting('app.tenant_id', true), '')::uuid);
```

Set the tenant inside the transaction, before any query:

```python
cursor.execute("SELECT set_config('app.tenant_id', %s, true)", (tenant_id,))
```

Three ways this fails silently:

1. **The app role owns the table.** Owners bypass RLS, and `postgres-setup`
   makes the app role the owner. `FORCE ROW LEVEL SECURITY` closes that gap. A
   separate non-owner runtime role is stricter still, because an owner can
   switch RLS off.
2. **`SECURITY DEFINER` functions** run with their owner's rights. A search
   function owned by a superuser, a `BYPASSRLS` role or an unforced table owner
   returns every tenant's rows. Use `SECURITY INVOKER`, the default, for search
   functions.
3. **`SET` instead of `SET LOCAL`** (or `set_config(..., false)`) behind a
   transaction pooler can hand one tenant's setting to another client.

Superusers always bypass RLS, so **test isolation as the app role**: insert rows
for two tenants, set one, and confirm a query sees only that tenant's rows and
that an unset tenant sees none. Keep the explicit `tenant_id` predicate in
queries too. It enables partition pruning and is a second line of defence.

An RLS policy is a filter like any other, so the iterative-scan notes apply.
