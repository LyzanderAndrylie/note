# PostgreSQL EXPLAIN & EXPLAIN ANALYZE: Reading Query Plans & Performance Tuning

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [PostgreSQL Official Documentation: Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html): Official guide to cost estimation, plan trees, scan/join nodes, and `EXPLAIN ANALYZE`
- [PostgreSQL Official Documentation: EXPLAIN Command Reference](https://www.postgresql.org/docs/current/sql-explain.html): Complete syntax and option definitions (`ANALYZE`, `BUFFERS`, `SETTINGS`, `WAL`, `VERBOSE`, `MEMORY`, `SERIALIZE`)
- [PostgreSQL Official Documentation: Planner Cost Constants](https://www.postgresql.org/docs/current/runtime-config-query.html#RUNTIME-CONFIG-QUERY-CONSTANTS): Tuning `seq_page_cost`, `random_page_cost`, `cpu_tuple_cost`, and `effective_cache_size`
- [Dalibo EXPLAIN Visualizer (PEV2)](https://explain.dalibo.com/): Interactive visual analyzer for `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` output
- [indexing.md](./indexing.md): Built-in PostgreSQL index types, composite ESR ordering, covering/partial/expression indexes, and HOT updates
- [row_oriented_heap.md](./row_oriented_heap.md): 8 KB heap pages, `ctid` pointers, and `shared_buffers` I/O mechanics
- [mvcc.md](./mvcc.md): Tuple visibility, snapshots, dead tuples, and why `VACUUM` affects Visibility Map `Heap Fetches`
- [json.md](./json.md): Querying `jsonb` columns and verifying GIN index usage in plans
- [advance_query.md](./advance_query.md): CTE inlining vs `MATERIALIZED`, `DISTINCT ON`, and `LATERAL` execution behavior

## Description

`EXPLAIN` and `EXPLAIN ANALYZE` reveal how PostgreSQL's cost-based query planner translates a declarative SQL query into a tree of physical execution operations (scans, joins, sorts, aggregates) and, with `ANALYZE`, how that plan actually performed at runtime. They solve the blind guesswork of query optimization by exposing I/O volume (`BUFFERS`), cardinality misestimates, disk spills, and unused indexes.

## Concepts

### 1. Query Pipeline: `EXPLAIN` vs. `EXPLAIN ANALYZE` & Essential Options

PostgreSQL processes every SQL statement through four stages: **Parse → Rewrite → Plan → Execute**. `EXPLAIN` stops after the **Planner**, whereas `EXPLAIN ANALYZE` runs the **Executor** and instruments every node with real wall-clock timings and row counts.

- **Cost-Based Planner**: Enumerates candidate execution plans using table statistics stored in `pg_statistic` (exposed via `pg_stats`) and cost parameters (`seq_page_cost = 1.0`, `random_page_cost = 4.0`—often lowered to `1.1` on NVMe/SSD—`cpu_tuple_cost = 0.01`), then picks the lowest estimated total cost.
- **`EXPLAIN` (Estimate Only)**: Does **not** execute the query; instant and safe on any query, but relies purely on statistics that may be stale or inaccurate.
- **`EXPLAIN ANALYZE` (Real Execution)**: **Actually runs the query** to completion, discarding the final client rows (unless `SERIALIZE` is set) while reporting both estimated and actual numbers.
- **Recommended Default Command**: Always include `BUFFERS` (and optionally `SETTINGS`) when diagnosing performance: `EXPLAIN (ANALYZE, BUFFERS) SELECT ...;` — timing fluctuates with cache warmth and CPU load, whereas **buffer counts measure exact 8 KB page I/O**.

> [!CAUTION]
> `EXPLAIN ANALYZE` **executes write queries** (`INSERT`, `UPDATE`, `DELETE`, or functions with side effects). Always wrap write statements inside a rolled-back transaction when profiling:
> `BEGIN; EXPLAIN (ANALYZE, BUFFERS) DELETE FROM orders WHERE status = 'cancelled'; ROLLBACK;`

| Option                 | Default                                   | What It Shows                                                                       | When to Use                                                |
| :--------------------- | :---------------------------------------- | :---------------------------------------------------------------------------------- | :--------------------------------------------------------- |
| `ANALYZE`              | `false`                                   | Executes query; adds `actual time`, `actual rows`, `loops`, `Execution Time`        | Every real performance investigation                       |
| `BUFFERS`              | `false` (`true` with `ANALYZE` in PG 18+) | 8 KB page hits, disk reads, dirty/written pages, and `temp` disk spills             | Always pair with `ANALYZE` to see true I/O work            |
| `VERBOSE`              | `false`                                   | Output column lists (`Output:`), schema-qualified tables, function calls            | Debugging projection bloat or ambiguous columns            |
| `SETTINGS`             | `false`                                   | Non-default planner configuration parameters (`work_mem`, `random_page_cost`)       | Sharing plans with teammates or debugging env drift        |
| `WAL`                  | `false`                                   | WAL records, full-page images (`fpi`), and bytes generated (needs `ANALYZE`)        | Profiling write-heavy `INSERT`/`UPDATE`/`DELETE`           |
| `TIMING`               | `true`                                    | Per-node actual timing (`TIMING OFF` removes clock-read overhead)                   | High-loop `Nested Loop` plans where `ANALYZE` skews time   |
| `FORMAT`               | `text`                                    | `text`, `json`, `yaml`, or `xml` output                                             | Use `FORMAT JSON` for visual tools like Dalibo PEV2        |
| `MEMORY` / `SERIALIZE` | `false`                                   | Planner memory usage (`MEMORY`) and result serialization cost (`SERIALIZE`, PG 17+) | Diagnosing huge planning times or wide `TOAST` output cost |

#### Interaction

```mermaid
flowchart LR
    SQL["SQL Statement"] --> Parse["Parser & Rewriter"]
    Parse --> Plan["Cost-Based Planner (reads pg_statistic)"]
    Plan -->|"EXPLAIN only"| EstOut["Return Estimated Plan Tree"]
    Plan -->|"EXPLAIN ANALYZE"| Exec["Executor (runs plan & collects timing + buffers)"]
    Exec --> ActOut["Return Estimated + Actual Plan Tree"]
```

```sql
-- Standard diagnostic command for SELECT
EXPLAIN (ANALYZE, BUFFERS, SETTINGS)
SELECT id, total_cents
FROM orders
WHERE user_id = 42 AND status = 'paid';

-- Safe profiling for UPDATE / DELETE (never commits changes)
BEGIN;
EXPLAIN (ANALYZE, BUFFERS)
UPDATE orders SET status = 'archived' WHERE created_at < '2025-01-01';
ROLLBACK;
```

---

### 2. Reading a Plan Tree & Decoding Every Metric

PostgreSQL executes plans using a pull-based iterator tree (the **Volcano model**): parent nodes pull rows from child nodes (`->`), so **data flows bottom-up / inside-out** from the deepest indented leaves up to the root node.

```text
Sort  (cost=48.12..48.20 rows=32 width=40) (actual time=0.842..0.845 rows=28 loops=1)
  Sort Key: created_at DESC
  Sort Method: quicksort  Memory: 27kB
  Buffers: shared hit=35 read=4
  ->  Index Scan using idx_orders_user on orders  (cost=0.43..47.32 rows=32 width=40) (actual time=0.041..0.790 rows=28 loops=1)
        Index Cond: (user_id = 42)
        Filter: (status = 'paid'::text)
        Rows Removed by Filter: 190
        Buffers: shared hit=35 read=4
Planning Time: 0.215 ms
Execution Time: 0.892 ms
```

- **Estimated Cost (`cost=startup..total`)**:
  - Expressed in arbitrary **cost units** anchored to `seq_page_cost = 1.0`—**never milliseconds**.
  - `startup`: Work required before returning the **first** row (near `0.00` for streaming nodes like `Seq Scan` or `Index Scan`; high for blocking nodes like `Sort`, `Hash`, or `Materialize` that must consume all input first).
  - `total`: Work required to return **all** rows. Queries with `LIMIT` heavily favor plans with low `startup` cost.
  - `rows`: Planner's estimated row count; `width`: estimated average row size in bytes.
- **Actual Time (`actual time=first_row..last_row` in ms)**:
  - **Inclusive of child nodes**: In the snippet above, `Sort` reports `0.845 ms` total, and its child `Index Scan` took `0.790 ms`, so the `Sort` node's **self time** is `0.845 - 0.790 = 0.055 ms`.
- **The `loops` Multiplier Gotcha**:
  - When a node runs multiple times (e.g., the inner side of a `Nested Loop` or parallel workers), **`actual time` and `actual rows` are averages per loop**, NOT totals!
  - True node time = `last_row_time × loops`; true rows returned = `actual rows × loops`.
  - Example: `(actual time=0.050..0.120 rows=2 loops=50000)` actually spent **$0.120 \times 50{,}000 = 6{,}000\text{ ms}$ (6 seconds)** and produced 100,000 rows.
- **Buffers (`8 KB` pages — inclusive of children)**:
  - `shared hit`: Pages served from PostgreSQL's RAM `shared_buffers` (fast, but very high hits still burn CPU).
  - `shared read`: Pages fetched from OS page cache or physical disk (slowest on cold cache).
  - `shared dirtied` / `written`: Pages modified or evicted dirty during the query.
  - `temp read` / `temp written`: **Disk spill** (a sort, hash join, or hash aggregate exceeded `work_mem`). Multiply count by `8 KB` to get MB spilled.
- **Cardinality Misestimation (`rows` vs. `actual rows`)**:
  - If estimated `rows` differs from `actual rows` by **10× or more**, the planner is making decisions based on a false picture (e.g., picking `Nested Loop` expecting 5 rows when 50,000 arrive).
  - Fixes: run `ANALYZE table_name;`, increase `ALTER TABLE t ALTER COLUMN c SET STATISTICS 1000;`, or create multivariate extended statistics (`CREATE STATISTICS`) when two columns are correlated (e.g., `city` and `postal_code`).
- **`Index Cond` vs. `Filter` (`Rows Removed by Filter`)**:
  - `Index Cond`: Applied inside the index tree—non-matching rows are never fetched from the heap.
  - `Filter`: Applied **after** fetching rows from the heap (or index). A large `Rows Removed by Filter` (like `190` above to keep `28`) indicates wasted I/O and a missing or poorly ordered composite index (e.g., `(user_id, status)`).

> [!TIP]
> **Quick Math for Buffer I/O**: Every PostgreSQL buffer is **8 KB** (128 buffers = 1 MB). A query reporting `Buffers: shared hit=128000` scanned **1 GB** of pages—even if it returned in 40 ms from warm RAM, it will saturate CPU and memory bandwidth under concurrency.

---

### 3. Scan Nodes: How PostgreSQL Reads Tables & Indexes

Scan nodes sit at the leaves of a plan tree and map directly to the storage and index mechanics in [indexing.md](./indexing.md) and [row_oriented_heap.md](./row_oriented_heap.md).

| Scan Node                                    | How It Works                                                                                      | When PostgreSQL Picks It                                                                             | Key Red Flags to Watch                                                                         |
| :------------------------------------------- | :------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------- |
| **`Seq Scan`**                               | Reads every 8 KB heap page sequentially from start to end                                         | Table is small, query returns a large fraction (>5–15%) of rows, or no usable index exists           | Huge `Rows Removed by Filter` on a large table                                                 |
| **`Index Scan`**                             | Walks index for matching `ctid`s, then fetches each heap page (random I/O)                        | Highly selective lookups (`<` a few % of table) or when index order avoids a `Sort`                  | High `shared read` on unclustered data; high `Rows Removed by Filter`                          |
| **`Index Only Scan`**                        | Reads keys + `INCLUDE` columns directly from index; checks Visibility Map (VM) instead of heap    | All requested columns exist in index (`INCLUDE` or key) and pages are all-visible                    | High **`Heap Fetches`** (means `VACUUM` hasn't refreshed the Visibility Map)                   |
| **`Bitmap Index Scan` + `Bitmap Heap Scan`** | 1) Collects matching `ctid`s into an in-memory bitmap; 2) Reads heap pages in physical page order | Medium selectivity, combining multiple indexes (`BitmapAnd` / `BitmapOr`), or **GIN / BRIN** indexes | **`Heap Blocks: lossy=...`** (bitmap exceeded `work_mem`, triggering full-page `Recheck Cond`) |
| **`TID Scan`**                               | Jumps directly to `(page, offset)` via `WHERE ctid = '(42,3)'`                                    | Explicit `ctid` predicates or internal maintenance batches                                           | Rarely appears in normal app queries                                                           |
| **`Parallel Seq/Index Scan`**                | Splits scan across background workers coordinated by `Gather` / `Gather Merge`                    | Large tables exceeding `min_parallel_table_scan_size`                                                | `Workers Launched < Workers Planned` (worker pool exhausted under load)                        |

#### Interaction

```mermaid
flowchart TD
    Pred["WHERE Predicate"] --> Choice{"Selectivity & Index Type"}
    Choice -->|"Very selective (< 1–5%) + all cols in index"| IOS["Index Only Scan (Check VM, skip heap if all-visible)"]
    Choice -->|"Very selective (< 1–5%) + extra heap cols"| IS["Index Scan (Index -> Random Heap Fetches)"]
    Choice -->|"Medium selectivity OR GIN / BRIN / Multi-index"| BIS["Bitmap Index Scan -> Bitmap Heap Scan (Sorted Page I/O)"]
    Choice -->|"Broad selectivity (> 10–20%) OR tiny table"| SS["Seq Scan (Sequential Heap I/O)"]
```

- **Why `Bitmap Heap Scan` Beats `Index Scan` at Medium Selectivity**: Fetching 50,000 scattered rows via `Index Scan` bounces randomly across heap pages and can visit the same 8 KB page repeatedly. `Bitmap Heap Scan` deduplicates page numbers and reads each matching heap page **once in sequential disk order**.
- **Understanding `Heap Blocks: exact=X lossy=Y`**: When the bitmap fits inside `work_mem`, PostgreSQL stores exact row offsets (`exact`). If the bitmap exceeds `work_mem`, it falls back to tracking only whole 8 KB page numbers (`lossy`) and must re-check `Recheck Cond` against every tuple on those lossy pages. Raising `work_mem` eliminates lossy blocks.

---

### 4. Join Algorithms: Nested Loop, Hash Join & Merge Join

When joining two tables (an **outer** input and an **inner** input), the planner chooses among three join algorithms based on row estimates, available indexes, join operator, and `work_mem`.

| Join Node         | Algorithm                                                                                   | Complexity                                                     | Best For                                                                                     | Failure Mode / Red Flag                                                                                        |
| :---------------- | :------------------------------------------------------------------------------------------ | :------------------------------------------------------------- | :------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------- |
| **`Nested Loop`** | For every outer row, probe inner input (ideally via an index)                               | $O(N \log M)$ with inner index; $O(N \cdot M)$ without         | Small outer set + indexed inner table, non-equality joins (`<`, `BETWEEN`), `LIMIT` queries  | Catastrophic when planner underestimates outer rows (`loops=100000`) or inner side is a `Seq Scan`             |
| **`Hash Join`**   | Build in-memory hash table on smaller (inner) input; stream larger (outer) input probing it | $O(N + M)$                                                     | Medium-to-large unsorted tables joined on equality (`=`)                                     | **`Batches: > 1`** + `temp written` (hash table exceeded `work_mem * hash_mem_multiplier` and spilled to disk) |
| **`Merge Join`**  | Walk two pre-sorted inputs in lockstep                                                      | $O(N + M)$ if pre-sorted; $O(N \log N + M \log M)$ with `Sort` | Very large datasets already ordered by B-Tree indexes, or output needs that exact sort order | Expensive external disk `Sort` children if inputs are not pre-sorted                                           |

- **`Memoize` Node (PostgreSQL 14+)**: Often wraps the inner side of a `Nested Loop` to cache results for repeated join keys in memory (`Hits`, `Misses`, `Evictions`). High `Hits` drastically reduces repeated index probes on skewed foreign keys; high `Evictions` means `work_mem` is too small for the distinct key set.

```text
-- Healthy Hash Join (fits in RAM: Batches: 1)
Hash Join  (cost=184.00..2910.45 rows=40000 width=72) (actual time=2.410..18.920 rows=39850 loops=1)
  Hash Cond: (o.customer_id = c.id)
  Buffers: shared hit=1120
  ->  Seq Scan on orders o  (actual time=0.012..6.201 rows=40000 loops=1)
  ->  Hash  (actual time=2.340..2.341 rows=5000 loops=1)
        Buckets: 8192  Batches: 1  Memory Usage: 398kB
        ->  Seq Scan on customers c  (actual time=0.008..1.120 rows=5000 loops=1)
```

---

### 5. Sort, Aggregation & Subquery Execution Nodes

Expensive queries often spend most of their time _above_ the scan nodes in sorting, grouping, or correlated subquery evaluation.

- **`Sort` & `Sort Method`**:
  - `quicksort Memory: ...kB`: Full dataset sorted in RAM (fast).
  - `top-N heapsort Memory: ...kB`: Used when `ORDER BY ... LIMIT k` is present; tracks only the top `k` rows in minimal RAM.
  - **`external merge Disk: ...kB`**: Sort exceeded `work_mem` and spilled temporary files to disk! Fix by adding an index matching the `ORDER BY` (ESR rule) or raising `work_mem` for that session/query.
- **`Incremental Sort` (PostgreSQL 13+)**: Exploits input that is already sorted on a prefix (e.g., index on `(tenant_id)` when sorting by `(tenant_id, created_at)`), sorting only small per-prefix batches in low memory.
- **`HashAggregate` vs. `GroupAggregate`**:
  - `HashAggregate`: Groups unsorted rows in a hash table; fast, but can spill to disk (`Disk Usage: ...kB`, PG 13+) if distinct groups exceed `work_mem`.
  - `GroupAggregate`: Streams pre-sorted rows in constant $O(1)$ memory; ideal when an index already matches `GROUP BY`.
- **`InitPlan` vs. `SubPlan`**:
  - **`InitPlan`** (uncorrelated subquery): Evaluated **once** before the main query runs—usually cheap.
  - **`SubPlan`** (correlated subquery): Executed **once per outer row** (check `loops=`). Rewrite as a `JOIN`, `LATERAL`, or CTE if `SubPlan` runs thousands of times.

---

### 6. Why PostgreSQL Ignores Your Index (Common Pitfalls)

Creating an index does not guarantee the planner will use it. When `EXPLAIN` still shows a `Seq Scan`, check these seven causes in order:

| Symptom / Query Pattern                                                                                                   | Why the Index Is Skipped                                                                  | Fix                                                                                                             |
| :------------------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------- |
| Small table or broad filter (>10–20% of rows)                                                                             | Sequential I/O is genuinely cheaper than random index + heap lookups                      | No fix needed—planner is right! (Verify with `BUFFERS`)                                                         |
| **Non-SARGable** function/math on indexed column: `WHERE LOWER(email) = '...'` or `WHERE DATE(created_at) = '2026-12-01'` | B-Tree indexes raw column values, not transformed results                                 | Rewrite as range (`created_at >= '2026-12-01' AND created_at < '2026-12-02'`) or create an **Expression Index** |
| **Implicit type mismatch**: `WHERE phone_varchar = 12345`                                                                 | PostgreSQL casts the indexed column (`phone_varchar::int`), invalidating the index        | Match parameter types strictly (`'12345'`)                                                                      |
| **Leading wildcard**: `WHERE name LIKE '%shoe%'`                                                                          | Standard B-Tree sorts left-to-right only                                                  | Create a `pg_trgm` **GIN** or **GiST** index (see [indexing.md](./indexing.md))                                 |
| **Broken leftmost prefix**: Index `(a, b)` queried with `WHERE b = 10`                                                    | Entries for `b` are scattered across every value of `a`                                   | Add an index starting with `b`, or reorder composite columns                                                    |
| **`OR` across different columns**: `WHERE a = 1 OR b = 2` (only `a` indexed)                                              | Must still scan full table for `b = 2`                                                    | Index both columns (enabling `BitmapOr`) or rewrite with `UNION ALL`                                            |
| **Stale statistics** or **high `OFFSET`** (`OFFSET 500000 LIMIT 20`)                                                      | Stale `pg_statistic` misleads cost model; `OFFSET` must still read & discard 500,000 rows | Run `ANALYZE`; replace deep `OFFSET` with keyset pagination (`WHERE (created_at, id) < ($1, $2)`)               |

---

### 7. Hands-On Learning Lab: Before & After `EXPLAIN (ANALYZE, BUFFERS)`

Run this self-contained playground in a local PostgreSQL instance (`psql`) to observe every index type and scan node directly.

#### a. Setup Playground Table (500,000 Rows)

```sql
CREATE TABLE demo_orders (
    id          BIGSERIAL PRIMARY KEY,
    user_id     INT NOT NULL,
    status      TEXT NOT NULL,
    total_cents INT NOT NULL,
    metadata    JSONB NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL
);

-- Populate 500,000 rows with physically ordered created_at
INSERT INTO demo_orders (user_id, status, total_cents, metadata, created_at)
SELECT
    (random() * 10000)::int,
    (ARRAY['paid', 'pending', 'cancelled', 'refunded'])[1 + (g % 4)],
    (random() * 50000)::int,
    jsonb_build_object(
        'channel', (ARRAY['web', 'ios', 'android'])[1 + (g % 3)],
        'vip', (g % 100 = 0)
    ),
    TIMESTAMPTZ '2025-01-01 00:00:00+00' + (g * INTERVAL '1 minute')
FROM generate_series(1, 500000) AS g;

-- Populate planner statistics and Visibility Map
VACUUM ANALYZE demo_orders;
```

---

#### b. Experiment 1: `Seq Scan` → `Index Scan` → `Index Only Scan`

**Step 1 (No index on `user_id`) — Full `Seq Scan` + `Sort`:**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, total_cents, created_at
FROM demo_orders
WHERE user_id = 42 AND status = 'paid'
ORDER BY created_at DESC
LIMIT 10;
```

```text
-- Typical output BEFORE indexing:
Limit  (cost=12840.22..12840.25 rows=10 width=20) (actual time=68.410..68.414 rows=10 loops=1)
  Buffers: shared hit=6842
  ->  Sort  (actual time=68.408..68.411 rows=10 loops=1)
        Sort Key: created_at DESC
        Sort Method: top-N heapsort  Memory: 25kB
        ->  Seq Scan on demo_orders  (actual time=0.290..68.370 rows=13 loops=1)
              Filter: ((user_id = 42) AND (status = 'paid'::text))
              Rows Removed by Filter: 499987
              Buffers: shared hit=6842
Execution Time: 68.450 ms
-- Observation: Scanned 6,842 pages (~53 MB) and discarded 499,987 rows just to return 10!
```

**Step 2 (Add ESR Covering B-Tree + `VACUUM`) — `Index Only Scan` with Zero `Sort` and Zero `Heap Fetches`:**

```sql
CREATE INDEX idx_demo_orders_esr_cover
    ON demo_orders (user_id, status, created_at DESC)
    INCLUDE (id, total_cents);

-- Refresh Visibility Map so Index Only Scan skips the heap
VACUUM demo_orders;

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, total_cents, created_at
FROM demo_orders
WHERE user_id = 42 AND status = 'paid'
ORDER BY created_at DESC
LIMIT 10;
```

```text
-- Typical output AFTER ESR covering index + VACUUM:
Limit  (cost=0.42..2.18 rows=10 width=20) (actual time=0.022..0.028 rows=10 loops=1)
  Buffers: shared hit=4
  ->  Index Only Scan using idx_demo_orders_esr_cover on demo_orders  (actual time=0.021..0.026 rows=10 loops=1)
        Index Cond: ((user_id = 42) AND (status = 'paid'::text))
        Heap Fetches: 0
        Buffers: shared hit=4
Execution Time: 0.045 ms
-- Observation: Buffers dropped from 6,842 -> 4 (~1,700x less I/O); Sort disappeared; Heap Fetches = 0!
```

---

#### c. Experiment 2: `BRIN` on Time-Series vs. `GIN` on `JSONB`

```sql
-- BRIN index for append-only created_at (tiny size on disk!)
CREATE INDEX idx_demo_orders_created_brin
    ON demo_orders USING brin (created_at) WITH (pages_per_range = 32);

-- GIN index for JSONB containment (@>)
CREATE INDEX idx_demo_orders_meta_gin
    ON demo_orders USING gin (metadata jsonb_path_ops);

-- Compare index sizes on disk
SELECT indexrelname, pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
WHERE relname = 'demo_orders';
-- Typical sizes:
--   idx_demo_orders_esr_cover  | ~22 MB
--   idx_demo_orders_meta_gin   | ~4 MB
--   idx_demo_orders_created_brin | ~24 kB  (almost 1,000x smaller!)

-- Both BRIN and GIN execute as Bitmap Index Scan -> Bitmap Heap Scan (with Recheck Cond)
EXPLAIN (ANALYZE, BUFFERS)
SELECT COUNT(*) FROM demo_orders
WHERE created_at >= '2025-12-01' AND created_at < '2025-12-02';

EXPLAIN (ANALYZE, BUFFERS)
SELECT COUNT(*) FROM demo_orders
WHERE metadata @> '{"vip": true, "channel": "ios"}';
```

---

#### d. Step-by-Step Query Tuning Workflow

##### Interaction

```mermaid
flowchart TD
    Start["Run EXPLAIN (ANALYZE, BUFFERS)"] --> Step1{"Find node with highest self-time or buffer count"}
    Step1 --> Step2{"Estimated rows off by >= 10x from actual rows?"}
    Step2 -->|"Yes"| FixStats["Run ANALYZE / increase statistics target / CREATE STATISTICS"]
    Step2 -->|"No"| Step3{"High temp read/written, external merge Disk, or lossy blocks?"}
    Step3 -->|"Yes"| FixMem["Eliminate sort via ESR index OR tune work_mem"]
    Step3 -->|"No"| Step4{"Seq Scan or Index Scan with high Rows Removed by Filter?"}
    Step4 -->|"Yes"| FixIdx["Check SARGability & add B-Tree (ESR) / Partial / GIN / BRIN index"]
    Step4 -->|"No"| Step5{"Index Only Scan with high Heap Fetches?"}
    Step5 -->|"Yes"| FixVac["Run VACUUM / tune autovacuum to keep Visibility Map fresh"]
    Step5 -->|"No"| Done["Check Nested Loop loops, SubPlans, or query rewrite"]
```
