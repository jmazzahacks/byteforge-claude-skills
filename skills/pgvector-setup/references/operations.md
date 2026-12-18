# Operating pgvector

Contents: bulk loading, what to monitor, vacuum and reindex, upgrading,
IVFFlat, quantization, troubleshooting.

## Bulk loading

Load first, index second. For large loads use `COPY` over a direct connection.
Long embedding jobs also belong there, not on the pooled connections that serve
user traffic. Compute embeddings outside the transaction either way.

```python
def copy_chunks(conn: Connection, csv_path: str) -> None:
    """Load a CSV whose embedding column holds text such as [0.1,0.2]."""
    with open(csv_path, "r", encoding="utf-8") as handle, conn.cursor() as cursor:
        cursor.copy_expert(
            """
            COPY document_chunks
                (document_id, source, chunk_index, content, token_count,
                 embedding, embedding_model)
            FROM STDIN WITH (FORMAT csv, HEADER true)
            """,
            handle,
        )
    conn.commit()
```

Binary `COPY` is faster for very large loads; pgvector-python has an example.
When replacing most of a table, dropping and rebuilding the index can beat
inserting through it, but searches are exact and slow in the meantime.

## What to monitor

**Recall**, on a schedule, with `check_vector_recall.py`. This is the only item
here that notices silently worse results.

**Application metrics**: latency, result count, share of empty results, and best
distance per search. A jump in empty results after a deploy usually means the
query model, the content or the cutoff changed.

**Index size against memory**:

```sql
SELECT indexrelname,
       pg_size_pretty(pg_relation_size(indexrelid)) AS size,
       idx_scan,
       idx_blks_hit,
       idx_blks_read,
       round(100.0 * idx_blks_hit / nullif(idx_blks_hit + idx_blks_read, 0), 1) AS hit_percent
FROM pg_stat_user_indexes
JOIN pg_statio_user_indexes USING (indexrelid, indexrelname)
WHERE indexrelname LIKE '%hnsw%' OR indexrelname LIKE '%ivfflat%';
```

Watch the trend rather than one magic number. A falling hit rate along with
rising latency means the index is outgrowing `shared_buffers`. `idx_blks_read`
also counts blocks served from the operating system cache, so it is not the same
as disk reads. Counters accumulate since the last statistics reset. Options: more
memory, `halfvec`, or quantization. `idx_scan = 0` on a busy table means queries
are not using the index.

**Coverage**: rows missing from the index cannot be found through it. `NULL`
vectors are never indexed, nor are zero vectors with cosine distance.

```sql
SELECT count(*) FROM document_chunks WHERE vector_norm(embedding) = 0;  -- halfvec: l2_norm(embedding)
SELECT embedding_model, count(*) FROM document_chunks GROUP BY embedding_model;
```

**Invalid indexes** from interrupted concurrent builds cost writes and serve no
reads:

```sql
SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;
```

## Vacuum and reindex

Deletes and updates leave dead entries in the graph. `VACUUM` removes them and
repairs the graph, but it can take long on a large HNSW index. Rebuilding first
makes it faster:

```bash
source bin/activate && python dev_scripts/build_vector_index.py --rebuild
```

```sql
VACUUM document_chunks;
```

Rebuild when measured recall or latency has drifted, or after replacing a large
share of rows. HNSW does not need a routine rebuild just because rows were
added. `REINDEX CONCURRENTLY` needs disk space for a second copy of the index.

The script's `--rebuild` applies its `--m` and `--ef-construction` arguments, so
repeat any non-default values used for the first build.

## Upgrading

Install the new package or image, then in **each database**:

```sql
ALTER EXTENSION vector UPDATE;
SELECT extversion FROM pg_extension WHERE extname = 'vector';
```

Read the changelog for the versions being crossed. After an upgrade that fixed
index corruption, such as 0.8.3 for HNSW vacuuming, rebuild affected indexes.

**Moving from 0.8 to 1.0:**

- HNSW iterative scans default to `strict_order`. Queries with a distance cutoff
  in the same `WHERE` as the index scan can become much slower. Move the cutoff
  outside a materialized CTE first, as the search template does.
- `ivfflat.probes` defaults to `-1`, meaning `sqrt(lists)`, instead of 1. Recall
  improves and queries do more work.
- Postgres 13 and 14 are no longer supported.
- Vector indexes use asynchronous I/O, so check `effective_io_concurrency`.
- The default Docker tags moved to Debian Trixie. Changing the Debian release
  under an existing data directory changes the C library's collations, which can
  invalidate **text** indexes. Stay on the `-bookworm` tag or plan a `REINDEX`.

A restore with `pg_dump` rebuilds vector indexes from scratch, so allow time and
`maintenance_work_mem` for it. The target needs pgvector installed.

## IVFFlat

Use it when HNSW's build time or memory is the real constraint. Build it only
after loading representative data:

```sql
CREATE INDEX CONCURRENTLY idx_document_chunks_embedding_ivfflat
ON document_chunks USING ivfflat (embedding {OPCLASS}) WITH (lists = 100);
```

- `lists`: start at `rows / 1000` up to 1 million rows, `sqrt(rows)` above.
- `ivfflat.probes`: start at `sqrt(lists)`. Higher means better recall, slower.
- Cluster centres are fixed at build time. Rebuild after large loads or when
  recall drops, and revisit `lists` as the table grows.
- Filtered queries need `SET LOCAL ivfflat.iterative_scan = relaxed_order`,
  which is off by default even in 1.0.

Measure it with `check_vector_recall.py --setting ivfflat.probes --values 5,10,20`.

## Quantization

When the index no longer fits in memory, in order of effort:

1. **Half precision index** on a `vector` column. Queries must repeat the cast
   exactly or the index is ignored:

   ```sql
   CREATE INDEX CONCURRENTLY idx_document_chunks_embedding_half_hnsw
   ON document_chunks USING hnsw ((embedding::halfvec({EMBEDDING_DIM})) halfvec_cosine_ops);

   SELECT id FROM document_chunks
   ORDER BY embedding::halfvec({EMBEDDING_DIM}) <=> '[...]'::halfvec({EMBEDDING_DIM})
   LIMIT 10;
   ```

2. **Binary quantization** with re-ranking by the full vectors. It supports up
   to 64,000 dimensions. Accuracy depends heavily on the model, so measure it:

   ```sql
   CREATE INDEX CONCURRENTLY idx_document_chunks_embedding_bit_hnsw
   ON document_chunks USING hnsw ((binary_quantize(embedding)::bit({EMBEDDING_DIM})) bit_hamming_ops);

   WITH candidates AS MATERIALIZED (
       SELECT id, embedding FROM document_chunks
       ORDER BY binary_quantize(embedding)::bit({EMBEDDING_DIM})
           <~> binary_quantize('[...]'::vector({EMBEDDING_DIM}))
       LIMIT 100
   )
   SELECT id FROM candidates
   ORDER BY embedding <=> '[...]'::vector({EMBEDDING_DIM})
   LIMIT 10;
   ```

Storage per row is `4 * dimensions + 8` bytes for `vector` and
`2 * dimensions + 8` for `halfvec`. Index size comes on top.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Query ignores the index | No `LIMIT`; ordering by an expression such as `1 - distance`; descending order; operator and operator class mismatch; table small enough that a scan is cheaper |
| Fewer rows than `LIMIT` | Filter with iterative scans off; scan or memory cap reached; `ef_search` below `LIMIT` on 0.8; `NULL` or zero vectors |
| Index build suddenly crawls | The graph no longer fits in `maintenance_work_mem`; Postgres prints a notice |
| Parallel build fails in Docker with a shared memory error | `--shm-size` is smaller than `maintenance_work_mem` |
| `column cannot have more than 2000 dimensions for hnsw index` | Use `halfvec` |
| `SET LOCAL can only be used in transaction blocks` | The setting had no effect; open a transaction |
| `different vector dimensions` | The query came from a different model than the column |
| `permission denied to create extension "vector"` | Create it once as superuser |
| `unrecognized configuration parameter "hnsw.ef_search"` on `SHOW` | The library is not loaded in this session yet; run any vector query first |

Check a plan with realistic data and the real query:

```sql
BEGIN;
SET LOCAL hnsw.ef_search = 100;
EXPLAIN (ANALYZE, BUFFERS) SELECT id FROM document_chunks
ORDER BY embedding {DISTANCE_OPERATOR} '[...]' LIMIT 10;
ROLLBACK;
```

To test whether the index *can* be used, add `SET LOCAL enable_seqscan = off`.
That is for diagnosis, not for production.
