# PostgreSQL Indexing: Internals, Index Types & Design Strategies

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 12, 2026               |

## References

- [PostgreSQL Official Documentation: Chapter 11. Indexes](https://www.postgresql.org/docs/current/indexes.html): Official reference for index types, multicolumn indexes, partial/expression indexes, covering indexes, and operator classes
- [PostgreSQL Official Documentation: CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html): Complete DDL syntax including `CONCURRENTLY`, `INCLUDE`, `WITH`, and `NULLS NOT DISTINCT`
- [PostgreSQL Official Documentation: Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html): Visibility Map mechanics, heap fetches, and `INCLUDE` columns
- [PostgreSQL Official Documentation: Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/current/storage-hot.html): How non-indexed column updates avoid index write amplification
- [Use The Index, Luke!](https://use-the-index-luke.com/): Practical guide to B-Tree internals, composite index column order, and SARGable predicates
- [explain_analyze.md](./explain_analyze.md): Reading `EXPLAIN (ANALYZE, BUFFERS)` query plans, scan nodes, join algorithms, and diagnosing unused indexes
- [row_oriented_heap.md](./row_oriented_heap.md): 8 KB heap page layout, line pointers, physical `ctid` addresses, and `shared_buffers`
- [mvcc.md](./mvcc.md): Tuple visibility (`xmin`/`xmax`), snapshots, dead tuples, and `VACUUM` mechanics
- [json.md](./json.md): Deep dive into `jsonb` storage, containment operators, and GIN `jsonb_ops` vs `jsonb_path_ops`
- [array.md](./array.md): Native PostgreSQL array types, operators (`@>`, `<@`, `&&`, `ANY`/`ALL`), functions, and GIN `array_ops` / `intarray` indexing
- [advance_query.md](./advance_query.md): Advanced SQL patterns (`DISTINCT ON`, `ON CONFLICT`, `LATERAL`) that rely heavily on targeted indexes

## Description

A **PostgreSQL index** is a separate, specialized on-disk data structure that maps column values (or expressions) to physical row addresses (`ctid`) in a table's heap file. It solves the cost of full-table sequential scans (`Seq Scan`) by trading extra disk space and write overhead for fast, selective lookups, sorted traversal, uniqueness enforcement, and specialized search over text, JSONB, ranges, and spatial data.

## Concepts

### 1. How Indexes Map to Heap Pages, MVCC & HOT Updates

PostgreSQL does **not** use clustered tables (unlike MySQL InnoDB's clustered primary key). Every table is an unordered **Heap File** of 8 KB pages, and **every index—including the primary key—is a secondary index** pointing to physical row locations (`ctid`).

- **Physical Pointer (`ctid`)**: Each index entry stores the indexed key value(s) plus a 6-byte `ctid = (page_number, item_offset)` identifying the exact tuple slot inside an 8 KB heap page (see [row_oriented_heap.md](./row_oriented_heap.md)).
- **No MVCC Visibility in Index Entries**: Index entries do **not** store `xmin` or `xmax` transaction metadata (see [mvcc.md](./mvcc.md)). During a standard `Index Scan`, PostgreSQL must still fetch the heap page to verify whether the tuple is visible to the current transaction snapshot.
- **Visibility Map (VM) & Index-Only Scans**: PostgreSQL maintains a lightweight **Visibility Map** (2 bits per 8 KB heap page) tracking whether every tuple on a page is visible to all active transactions (`all-visible`) and frozen (`all-frozen`). If a query only needs columns present in the index **and** the VM marks the target heap page as all-visible, PostgreSQL skips the heap lookup completely (**Index-Only Scan**).
- **Write Amplification & HOT (Heap-Only Tuple) Updates**:
  - Because PostgreSQL performs non-in-place MVCC updates, updating a row creates a new tuple with a new `ctid`. Normally, **every index on the table** must insert a new entry pointing to that new `ctid`.
  - **HOT Optimization**: If an `UPDATE` modifies **only non-indexed columns** and the new tuple fits on the **same 8 KB heap page**, PostgreSQL skips all index updates and chains the old tuple to the new tuple inside the heap page via `t_ctid`.
  - Adding redundant indexes directly hurts write throughput because any index touching a frequently updated column disables HOT updates for that column.

> [!IMPORTANT]
> **When `Index-Only Scan` Actually Skips the Heap**: An `Index-Only Scan` is only possible when **every column referenced by the query** (`SELECT`, `WHERE`, `ORDER BY`, etc.) is present in the index (as key or `INCLUDE` columns). If any selected or filtered column is missing from the index (e.g., `SELECT *`), PostgreSQL falls back to a regular `Index Scan` and must fetch the heap pages into `shared_buffers`. Even when all columns are covered, any heap page not marked `all-visible` in the Visibility Map still requires a heap fetch (`Heap Fetches > 0` in `EXPLAIN ANALYZE`) to verify MVCC visibility.

#### Interaction

```mermaid
flowchart LR
    Query["SQL Query: WHERE email = 'a@b.com'"] --> Index["Index Relation (8 KB Pages)"]
    Index -->|"Returns ctid (page 42, slot 3)"| VMCheck{"All requested columns in index AND page all-visible in VM?"}
    VMCheck -->|"Yes (Index-Only Scan)"| Result["Return Row Directly"]
    VMCheck -->|"No (Index Scan)"| Heap["Fetch Heap Page 42 into shared_buffers"]
    Heap -->|"Check xmin/xmax visibility & read other columns"| Result
```

> [!TIP]
> For update-heavy tables, setting a table's `fillfactor` below 100 (e.g., `ALTER TABLE accounts SET (fillfactor = 80);`) leaves free space on each 8 KB heap page so future `UPDATE`s can stay on the same page and qualify for **HOT updates**.

---

### 2. PostgreSQL Built-In Index Types (Access Methods)

PostgreSQL supports pluggable index access methods via `CREATE INDEX ... USING <method>`. Choosing the right access method depends on the **data type**, **query operators**, **physical data ordering**, and **read/write ratio**.

| Index Type           | Underlying Structure                                        | Supported Operators                                                  | Best Use Case                                                                                           | Relative Size   | Write Cost                      | Supports `UNIQUE` / `Index-Only` |
| :------------------- | :---------------------------------------------------------- | :------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------ | :-------------- | :------------------------------ | :------------------------------- |
| **B-Tree** (default) | Balanced Lehman-Yao B+-Tree                                 | `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, `IN`, `IS NULL`, prefix `LIKE` | General-purpose equality, ranges, sorting (`ORDER BY`), primary/unique keys                             | Medium          | Low–Medium                      | Yes / Yes                        |
| **Hash**             | Linear hash buckets (32-bit hash)                           | `=` only                                                             | Pure equality on long scalar values (URLs, SHA hashes)                                                  | Small–Medium    | Low                             | No / No                          |
| **GIN**              | Inverted index (key B-Tree + posting lists/trees)           | `@>`, `<@`, `?`, `?\|`, `?&`, `&&`, `@@`, `@?`                       | Multi-valued data: `jsonb`, arrays, full-text (`tsvector`), `pg_trgm` substring `LIKE`                  | Medium–Large    | High (batched via pending list) | No / No                          |
| **GiST**             | Lossy balanced search tree (R-Tree / bounding boxes)        | `&&`, `@>`, `<@`, `<<`, `>>`, `<->` (KNN), `@@`                      | Geospatial (PostGIS), range types, exclusion constraints, nearest-neighbor (`KNN`), write-heavy trigram | Small–Medium    | Medium                          | No / Yes (selected opclasses)    |
| **SP-GiST**          | Non-balanced space-partitioned trees (radix/trie/quad-tree) | `=`, `<`, `>`, `&&`, `@>`, `<@`, `^@`, `<->`                         | Naturally clustered/hierarchical keys: IP (`inet`), phone prefixes, 2D points, text prefixes            | Small–Medium    | Low–Medium                      | No / Yes (selected opclasses)    |
| **BRIN**             | Min/max (or bloom) summary per page block range             | `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`                                 | Huge append-only tables physically correlated with disk order (`created_at`, serial `id`)               | Tiny (KB vs GB) | Negligible                      | No / No                          |

#### Interaction

```mermaid
flowchart TD
    Start["Choose PostgreSQL Index Type"] --> Q1{"Huge append-only table with column correlated to disk order?"}
    Q1 -->|"Yes (e.g. logs, time-series)"| BRIN["Use BRIN"]
    Q1 -->|"No"| Q2{"Multi-valued column: JSONB, Array, tsvector, or LIKE '%sub%'?"}
    Q2 -->|"Yes"| Q3{"Read-heavy exact match or write-heavy / KNN ranking?"}
    Q3 -->|"Read-heavy containment / FTS / substring"| GIN["Use GIN"]
    Q3 -->|"Write-heavy or KNN similarity ORDER BY <->"| GiST1["Use GiST"]
    Q2 -->|"No"| Q4{"Geometric, PostGIS, Range overlap, or Exclusion Constraint?"}
    Q4 -->|"Yes"| Q5{"Overlapping bounding boxes or non-overlapping prefixes / IPs?"}
    Q5 -->|"Spatial / Ranges / EXCLUDE"| GiST2["Use GiST"]
    Q5 -->|"IP/CIDR, Quad-tree points, Text prefix"| SPGiST["Use SP-GiST"]
    Q4 -->|"No"| Q6{"Strictly '=' on very long keys without UNIQUE or ORDER BY?"}
    Q6 -->|"Yes"| Hash["Consider Hash (or B-Tree)"]
    Q6 -->|"No (95% of OLTP workloads)"| BTree["Use B-Tree (Default)"]
```

---

#### a. B-Tree (Default Access Method)

The default and most versatile index type in PostgreSQL, implemented as a **Lehman-Yao high-concurrency B+-Tree**.

![btree_index.jpg](./attachments/btree_index.jpg)

- **How It Works**: Internal nodes store separator keys for $O(\log N)$ tree descent; leaf pages are doubly linked so PostgreSQL can scan ranges forward or backward sequentially without re-descending the tree. Sibling right-links let readers traverse safely during concurrent page splits without holding heavy locks.
- **Deduplication (PostgreSQL 13+)**: Repeated identical keys in leaf pages are automatically merged into compact posting lists, dramatically reducing index size for low-cardinality columns (e.g., `status`, `country_code`).
- **Primary Keys & Sequential `BIGINT` Footprint**: Because PostgreSQL stores tables as unordered heaps, a `PRIMARY KEY` on `BIGINT` (`BIGSERIAL` / identity) stores every row's key + 6-byte `ctid` in leaf pages (~20 bytes/entry: 8 B key + 8 B tuple header + 4 B line pointer → ~21–22 MB per 1M rows, ~2.1–2.2 GB per 100M rows). In return, point lookups (`WHERE id = 42000`) jump directly to **1 heap page (8 KB)** and enforce `UNIQUE` / `PRIMARY KEY` constraints.
- **Sorting & Extremes**: Satisfies `ORDER BY`, `GROUP BY`, `DISTINCT ON`, `MIN()`, and `MAX()` directly from index order without an explicit `Sort` node.
- **Pattern Matching Gotcha**: Standard B-Tree indexes support `LIKE 'prefix%'` **only** if the database collation is `C`/`POSIX` or the index explicitly uses an operator class like `text_pattern_ops` / `varchar_pattern_ops`. They can **never** accelerate leading wildcards (`LIKE '%suffix'`).

```sql
-- Standard B-Tree index (USING btree is optional)
CREATE INDEX idx_orders_created_at ON orders (created_at);

-- Check current database collation
SELECT datname, datcollate FROM pg_database WHERE datname = current_database();

-- B-Tree supporting LIKE 'abc%' under non-C locales (e.g., en_US.UTF-8)
CREATE INDEX idx_users_username_prefix ON users (username text_pattern_ops);
```

> [!NOTE]
> **Why `C`/`POSIX` Collation Matters for `LIKE 'prefix%'`**: `C` (aliased as `POSIX`) is the standard Unix locale that sorts strings strictly **byte-by-byte** (raw ASCII / UTF-8 code-point order). To use a B-Tree for `LIKE 'abc%'`, PostgreSQL rewrites it into a range scan (`>= 'abc' AND < 'abd'`), which is only guaranteed to stay contiguous under byte-wise ordering. Linguistic locales like `en_US.UTF-8` use dictionary rules (ignoring punctuation or interleaving case), so PostgreSQL ignores a standard B-Tree for `LIKE 'abc%'` unless the index uses `text_pattern_ops` / `varchar_pattern_ops` to enforce byte-by-byte ordering.

##### B-Tree Expression Index for JSONB

When querying or enforcing uniqueness on a **known scalar field** inside a `jsonb` column, a **B-Tree expression index** is much smaller and faster than a GIN index—and unlocks capabilities GIN does not support (`UNIQUE` constraints, `ON CONFLICT`, range comparisons `<`/`>`, and `ORDER BY`; see [json.md](./json.md)).

![btree_json_expression_index.jpg](./attachments/btree_json_expression_index.jpg)

- **How It Works**: On every `INSERT`/`UPDATE`, PostgreSQL evaluates the `IMMUTABLE` extraction expression (e.g., `(payload ->> 'external_id')`) and stores only that scalar value in a standard B-Tree.
- **Exact Expression Requirement**: Queries and `ON CONFLICT` targets must repeat the **exact** indexed expression (double parentheses are required around expressions in `CREATE INDEX`).
- **`->>` vs. `->` & `NULL`s**: `->>` extracts `text` (so JSON `123` and `"123"` collide as `'123'`), while `->` preserves `jsonb` types. Missing keys evaluate to SQL `NULL`—combine with `WHERE payload ->> 'external_id' IS NOT NULL` to keep the index compact, or `NULLS NOT DISTINCT` (PG 15+) to restrict `NULL`s.

```sql
-- Enforce unique external_id inside a JSONB payload (also supports ON CONFLICT)
CREATE UNIQUE INDEX uq_events_external_id
    ON events ((payload ->> 'external_id'))
    WHERE payload ->> 'external_id' IS NOT NULL;

-- Uses the B-Tree expression index
SELECT id, payload
FROM events
WHERE payload ->> 'external_id' = 'evt_042';

-- Range & sorting on a numeric JSONB field (cast must be IMMUTABLE)
CREATE INDEX idx_events_amount
    ON events (((payload ->> 'amount')::numeric));
```

---

#### b. Hash Index

Stores only a **32-bit hash code** of the indexed value alongside the heap `ctid`, organized into hash buckets.

![hash_index.jpg](./attachments/hash_index.jpg)

- **How It Works**: Evaluates the hash function on the lookup constant, jumps directly to the bucket, and compares 32-bit hash codes. Because the index does **not** store the original column value (only `(32-bit hash, ctid)`) and two different values can collide on a 32-bit hash, PostgreSQL **always fetches the target heap page into `shared_buffers`** to recheck the actual column value and verify MVCC visibility (`xmin`/`xmax`)—which is why `Index-Only Scan` is never supported.
- **Strengths**: Smaller index footprint and faster lookups than B-Tree when indexing **very wide values** (e.g., 2 KB URLs or long tokens) queried strictly with `=`.
- **Limitations**:
  - Supports **only `=`** (no `<`, `>`, `BETWEEN`, `ORDER BY`).
  - Does **not** support `UNIQUE` constraints, composite (multicolumn) indexes, or `Index-Only Scan`.
  - Safe and WAL-logged since **PostgreSQL 10** (avoid on legacy versions `< 10`).

```sql
CREATE INDEX idx_links_url_hash ON short_links USING hash (original_url);

-- Accelerated by Hash index
SELECT id FROM short_links WHERE original_url = 'https://example.com/very/long/path';
```

---

#### c. GIN (Generalized Inverted Index)

An **inverted index** designed for columns whose values are composite containers of multiple searchable elements.

![gin_index.jpg](./attachments/gin_index.jpg)

- **How It Works**: Decomposes each row's value into individual elements (JSON keys/values, array items, text lexemes, or 3-character trigrams). An **Entry B-Tree** stores unique sorted keys, and each leaf entry maps its key to sorted, varbyte-compressed heap `ctid`s:
  - **Posting List (inline)**: When a key matches few rows, its `ctid` list is stored directly inside the Entry B-Tree leaf tuple.
  - **Posting Tree (separate B-Tree of `ctid`s)**: When a high-frequency key's posting list exceeds ~1/3 of an 8 KB page (~2.7 KB), GIN promotes it into its own B-Tree keyed by `ctid` and stores a root block pointer in the Entry B-Tree leaf.

![gin_tree_structure.jpg](./attachments/gin_tree_structure.jpg)

- **Read vs. Write Trade-Off**:
  - **Reads**: Extremely fast for containment (`@>`), array overlap (`&&`), full-text (`@@`), and substring matching (`LIKE '%term%'` via `pg_trgm`).
  - **Writes**: Expensive because inserting one row may touch dozens or hundreds of posting lists.
- **Pending List (`fastupdate`)**: Enabled by default (`fastupdate = on`). New entries accumulate in an unsorted **pending list** (up to `gin_pending_list_limit`, default `4 MB`) to keep writes fast. Once full, the next writer (or `VACUUM`) flushes the entire list into the main tree—which can cause sudden tail-latency spikes. Disable `fastupdate = off` if predictable write latency matters more than peak bulk insert throughput.
- **JSONB Operator Classes** (see [json.md](./json.md); requires `jsonb`—plain text `json` cannot use GIN directly):
  - `jsonb_ops` (default): Indexes every key and scalar value separately; supports `@>`, `?`, `?|`, `?&`, `@?`, `@@`. Containment queries intersect posting lists for each key/value and recheck the heap (since nesting structure is not stored in the index).
  - `jsonb_path_ops`: Hashes full root-to-value paths into a single entry; typically 20–50% smaller and faster for `@>`, `@?`, `@@` (single hash lookup + heap recheck for collisions), but does **not** support key-existence (`?`, `?|`, `?&`).

![gin_jsonb_index.jpg](./attachments/gin_jsonb_index.jpg)

```sql
-- 1a. JSONB default GIN index (jsonb_ops): supports both containment (@>) and key existence (?)
CREATE INDEX idx_events_payload_gin ON events USING gin (payload);
SELECT id FROM events WHERE payload @> '{"user": {"tier": "vip"}}';
SELECT id FROM events WHERE payload ? 'role';

-- 1b. JSONB compact GIN index (jsonb_path_ops): smaller & faster for @>, no ? operator
CREATE INDEX idx_events_payload_path_gin ON events USING gin (payload jsonb_path_ops);
SELECT id FROM events WHERE payload @> '{"user": {"tier": "vip"}}';

-- 1c. Fixed hot JSON/JSONB scalar field: prefer a B-Tree expression index (also works on plain json)
CREATE INDEX idx_events_user_tier_btree ON events ((payload->'user'->>'tier'));

-- 2. Array overlap / containment index
CREATE INDEX idx_articles_tags_gin ON articles USING gin (tags);

-- 3. Full-text search index
CREATE INDEX idx_articles_fts_gin ON articles USING gin (to_tsvector('english', title || ' ' || body));

-- 4. Substring LIKE '%foo%' / ILIKE index (requires pg_trgm extension)
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_products_name_trgm ON products USING gin (name gin_trgm_ops);
```

---

#### d. GiST (Generalized Search Tree)

A balanced, extensible tree framework for data that lacks a strict 1D linear sort order (2D geometry, intervals, sets, similarity).

![gist_index.jpg](./attachments/gist_index.jpg)

- **How It Works**: Internal nodes store a **bounding predicate** (such as a minimum bounding rectangle for coordinates or a union interval for ranges) that encloses all keys in its subtree. Because sibling bounding boxes can overlap, a search may descend multiple branches and often produces **lossy** candidates that require a heap recheck.
- **Exclusive Superpowers**:
  - **Range Overlaps & Exclusion Constraints**: Enforce invariants like "no two reservations for the same room can overlap in time" (`btree_gist` + `EXCLUDE USING gist`).
  - **KNN (K-Nearest Neighbor) Ordering**: Efficiently answers `ORDER BY location <-> point(x, y) LIMIT 10` without scanning the whole table.
- **GiST vs. GIN for Full-Text & Trigrams**:
  - **GIN**: ~3× faster lookups, ~3× slower builds/updates, larger on disk.
  - **GiST**: Faster writes, smaller index, supports KNN similarity ordering (`ORDER BY col <-> 'query'`), but slower exact lookups due to lossy signature rechecks.

```sql
-- Prevent overlapping room bookings using GiST exclusion constraint
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE bookings (
    id         BIGSERIAL PRIMARY KEY,
    room_id    INT NOT NULL,
    during     TSTZRANGE NOT NULL,
    EXCLUDE USING gist (room_id WITH =, during WITH &&)
);

-- Nearest-neighbor search on PostgreSQL geometric points
CREATE INDEX idx_stores_location_gist ON stores USING gist (location);
SELECT id, name FROM stores ORDER BY location <-> point(106.8456, -6.2088) LIMIT 5;
```

---

#### e. SP-GiST (Space-Partitioned GiST)

A framework for **non-balanced**, disk-based trees that recursively partition the search space into **non-overlapping** regions (quad-trees, k-d trees, radix/prefix trees).

![spgist_index.jpg](./attachments/spgist_index.jpg)

- **How It Works**: Unlike GiST—where sibling bounding boxes may overlap—SP-GiST divides space cleanly so a lookup follows a single deterministic path, avoiding redundant branch exploration on skewed or clustered data.
- **Best Use Cases**:
  - IP address / CIDR subnet containment (`inet` / `cidr` with `<<`, `>>`, `&&`).
  - Prefix-heavy strings (URLs, phone numbers, hierarchical paths with `^@` or `LIKE 'prefix%'`).
  - 2D points (`point`) and ranges (`range_ops`) with heavy spatial clustering.

```sql
-- Subnet containment lookups on IP/CIDR columns
CREATE INDEX idx_access_logs_ip_spgist ON access_logs USING spgist (client_ip);

SELECT * FROM access_logs WHERE client_ip << inet '10.20.0.0/16';
```

---

#### f. BRIN (Block Range Index)

Stores only lightweight **summary metadata** (default: `min` and `max` values) for contiguous groups of heap pages rather than indexing individual rows.

![brin_index.jpg](./attachments/brin_index.jpg)

- **How It Works**: Groups physical heap pages into fixed blocks controlled by `pages_per_range` (default `128` pages = `1 MB` of table data). When querying `WHERE created_at >= '2026-12-01'`, PostgreSQL skips every page range whose `[min, max]` interval cannot match and uses a **Bitmap Index Scan** + **Bitmap Heap Scan** to scan only the remaining candidate blocks.
- **Size & Write Advantage**: For a 100 GB append-only log table, a B-Tree on `created_at` can exceed 2–4 GB, whereas a BRIN index is often **< 100 KB** with almost zero insert overhead.
- **Point Lookups vs. Large Range Scans (and Primary Keys)**: Because BRIN only stores `[min, max]` per block range, a single point lookup (`WHERE id = 42000`) must fetch and recheck **all `pages_per_range` heap pages** (default 128 pages = 1 MB, vs. 1 page = 8 KB with B-Tree), and BRIN **cannot** enforce `UNIQUE` / `PRIMARY KEY` constraints—even on sequential `BIGSERIAL` IDs. BRIN shines on **large range scans** over huge append-only tables (e.g., querying the latest day of a 100 GB table, where both B-Tree and BRIN read roughly the same matching heap pages while BRIN skips the other 99 GB with a < 100 KB index).
- **Strict Requirement (Physical Correlation)**: BRIN works **only** when column values correlate strongly with physical row order on disk (check `pg_stats.correlation` near `+1.0` or `-1.0`). Frequent `UPDATE`s, out-of-order inserts, or `VACUUM` space reuse scatter values across pages and destroy BRIN selectivity.
- **Modern Operator Classes (PostgreSQL 14+)**:
  - `minmax_multi_ops`: Stores multiple sub-ranges per block range—resilient to occasional out-of-order outlier timestamps.
  - `bloom_ops`: Stores a Bloom filter per block range—accelerates equality (`=`) on loosely grouped non-monotonic columns (e.g., `tenant_id` in batched imports).

```sql
-- Check physical correlation before choosing BRIN (want close to 1.0 or -1.0)
SELECT attname, correlation
FROM pg_stats
WHERE tablename = 'audit_logs' AND attname = 'created_at';

-- Standard BRIN with tighter granularity (32 pages = 256 KB per range)
CREATE INDEX idx_audit_logs_created_brin
    ON audit_logs USING brin (created_at)
    WITH (pages_per_range = 32);

-- PostgreSQL 14+ minmax-multi BRIN for mostly-ordered timestamps with outliers
CREATE INDEX idx_audit_logs_created_multi_brin
    ON audit_logs USING brin (created_at timestamptz_minmax_multi_ops);
```

> [!NOTE]
> **Bonus Contrib Index (`bloom`)**: PostgreSQL also ships the optional `bloom` extension (`CREATE EXTENSION bloom;`), which creates fixed-size Bloom filter signatures across many columns at once. It is useful when queries filter by arbitrary combinations of `=` conditions across 5–10+ columns where creating dozens of composite B-Trees is impractical.

---

### 3. Composite (Multicolumn) Indexes & The ESR Rule

A composite B-Tree index on `(a, b, c)` sorts entries lexicographically: first by `a`, ties broken by `b`, and further ties broken by `c`. Column order is the single most important factor in index effectiveness.

- **Leftmost Prefix Rule**:
  - An index on `(tenant_id, status, created_at)` accelerates:
    - `WHERE tenant_id = 42`
    - `WHERE tenant_id = 42 AND status = 'paid'`
    - `WHERE tenant_id = 42 AND status = 'paid' AND created_at >= '2026-01-01'`
  - It is **ineffective** for `WHERE status = 'paid'` or `WHERE created_at >= '2026-01-01'` without `tenant_id` (PostgreSQL 18 introduced B-Tree skip scan for low-cardinality leading columns, but a properly ordered leading column remains vastly faster).
- **ESR Rule (Equality → Sort → Range)**:
  1. **Equality (`=`)** columns first: narrows the search to a single contiguous slice of the B-Tree.
  2. **Sort (`ORDER BY`)** columns next: rows within the equality slice are already ordered, avoiding an explicit `Sort` node.
     - **Why no range filter can precede it**: If a range predicate on another column comes first (e.g., `(tenant_id, total, created_at)` for `total > 100 ORDER BY created_at`), `created_at` is only sorted within each distinct `total` value rather than globally—breaking global sort order and forcing PostgreSQL to run an explicit `Sort` node. (If the range and `ORDER BY` are on the _same_ column, that single column satisfies both.)
  3. **Range (`>`, `<`, `BETWEEN`, `>=`)** columns last: once a range matches multiple values of column `b`, subsequent column `c` is **not** globally sorted across that range, so PostgreSQL cannot use `c` to stop scanning early or satisfy `ORDER BY c`.
- **Sort Direction (`ASC` / `DESC` / `NULLS FIRST|LAST`)**:
  - Single-column B-Trees can be scanned backward (`Index Scan Backward`) at the same speed as forward, so `DESC` is unnecessary on single-column indexes.
  - Direction **does matter** on composite indexes with mixed sort orders (e.g., `ORDER BY tenant_id ASC, created_at DESC`).

![composite_esr_rule.jpg](./attachments/composite_esr_rule.jpg)

```sql
-- Target query:
-- SELECT id, total
-- FROM orders
-- WHERE tenant_id = 7 AND status = 'paid' AND created_at >= '2026-11-01'
-- ORDER BY created_at DESC
-- LIMIT 20;

-- GOOD: Equality (tenant_id, status) first, then Range/Sort (created_at DESC)
CREATE INDEX idx_orders_tenant_status_created
    ON orders (tenant_id, status, created_at DESC);

-- BAD: Range column first prevents efficient filtering on status and breaks sort order
-- CREATE INDEX idx_orders_bad ON orders (created_at DESC, tenant_id, status);
```

> [!NOTE]
> **What "Contiguous Slice" Means in B-Tree Leaf Pages**: A composite index `(tenant_id, status, created_at)` stores all leaf entries as one sorted list. Equality predicates (`tenant_id = 7 AND status = 'paid'`) pin the prefix to one uninterrupted range of neighboring leaf entries—and inside that slice, `created_at` is already strictly ordered (`Nov 01`, `Nov 05`, `Nov 12`), so PostgreSQL can scan straight through without a `Sort` node. By contrast, a range predicate on `status` (e.g., matching both `'paid'` and `'pending'`) spans multiple groups whose `created_at` values restart per group (`Nov 01, Nov 05, Nov 12, Nov 02`), breaking global sort order.

---

### 4. Covering, Partial, Expression & Unique Indexes

Beyond choosing the access method and column order, PostgreSQL offers four structural index modifiers that dramatically cut index size and heap I/O.

| Pattern                           | Syntax                                       | Primary Benefit                                                                                      | Key Gotcha                                                                                                            |
| :-------------------------------- | :------------------------------------------- | :--------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------- |
| **Covering (`INCLUDE`)**          | `ON t (a) INCLUDE (b, c)`                    | Enables `Index-Only Scan` without bloating upper B-Tree branch pages or adding columns to uniqueness | Included columns cannot be used in `WHERE` or `ORDER BY`; requires `VACUUM` to keep VM fresh                          |
| **Partial (`WHERE`)**             | `ON t (a) WHERE status = 'open'`             | Shrinks index to only hot/active rows; enforces conditional uniqueness                               | Query `WHERE` must **logically imply** the index predicate or planner ignores it                                      |
| **Expression (Functional)**       | `ON t (LOWER(email))`                        | Accelerates transformed/computed filters without modifying table schema                              | Query must repeat the **exact** expression; expression must be `IMMUTABLE`                                            |
| **Unique (`NULLS NOT DISTINCT`)** | `CREATE UNIQUE INDEX ... NULLS NOT DISTINCT` | Enforces data integrity at database level; `NULLS NOT DISTINCT` (PG 15+) allows at most one `NULL`   | Default (`NULLS DISTINCT`) treats `NULL != NULL` (multiple `NULL`s allowed); PG < 15 needs a partial index workaround |

> [!NOTE]
> **How `NULLS NOT DISTINCT` Behaves (Single-Column vs. Composite)**:
>
> - **Single-column** (`ON t (email) NULLS NOT DISTINCT`): allows **at most one `NULL`** in the entire table; a second `NULL` triggers a unique violation.
> - **Composite** (`ON api_keys (tenant_id, key_name) NULLS NOT DISTINCT`): treats `NULL = NULL` **per tuple**, so `(1, NULL)` + `(1, NULL)` is **rejected** (duplicate), while `(1, NULL)` + `(2, NULL)` is **allowed** (different `tenant_id`). Without `NULLS NOT DISTINCT` (default `NULLS DISTINCT`), `(1, NULL)` can be inserted unlimited times because SQL treats `NULL != NULL`.

```sql
-- 1. Covering Index: lookup by user_id, return status & total without touching the heap
CREATE INDEX idx_orders_user_covering
    ON orders (user_id)
    INCLUDE (status, total_cents);

-- 2. Partial Index: index only active jobs (e.g., 1% of a 50M-row table)
CREATE INDEX idx_jobs_pending
    ON background_jobs (scheduled_at)
    WHERE status = 'pending';

-- Conditional uniqueness: active users must have unique email; soft-deleted users can share
CREATE UNIQUE INDEX uq_users_active_email
    ON users (LOWER(email))
    WHERE deleted_at IS NULL;

-- 3. Expression Index: case-insensitive lookup (query must use LOWER(email))
CREATE INDEX idx_users_lower_email ON users (LOWER(email));

-- 4. Unique Index treating NULL as equal (PostgreSQL 15+)
CREATE UNIQUE INDEX uq_api_keys_tenant_name
    ON api_keys (tenant_id, key_name)
    NULLS NOT DISTINCT;

-- Workaround for PostgreSQL < 15: pair a standard unique index with a partial unique index for NULLs
CREATE UNIQUE INDEX uq_api_keys_tenant_name_non_null
    ON api_keys (tenant_id, key_name)
    WHERE key_name IS NOT NULL;

CREATE UNIQUE INDEX uq_api_keys_tenant_null_name
    ON api_keys (tenant_id)
    WHERE key_name IS NULL;
```

> [!WARNING]
> **Expression Index Immutability Trap (`timestamptz` vs. `::date`)**:
>
> - **Direct `timestamptz` indexing works without conversion**: Internally, `timestamptz` is stored as a UTC microsecond integer, so ordering and comparisons (`=`, `<`, `>=`) never depend on the session `TimeZone`. `CREATE INDEX ON orders (created_at)` works directly.
> - **Why direct `::date` fails on `timestamptz`**: Expressions in indexes must be `IMMUTABLE` (same input always produces same output regardless of session settings). Extracting a calendar date from `timestamptz` (`::date` / `DATE(...)`) depends on the session `TimeZone` — e.g., `2026-12-10 23:00:00+00` is `2026-12-10` in UTC, but `2026-12-11` in `UTC+7`. Because the output varies by session `TimeZone`, `timestamptz::date` is `STABLE`, not `IMMUTABLE`, so PostgreSQL rejects `CREATE INDEX ON orders ((created_at::date))`. _(For plain `timestamp` without time zone, `created_at::date` is already `IMMUTABLE` directly.)_
> - **How `AT TIME ZONE 'UTC'` fixes it**: Pinning to a fixed timezone converts `timestamptz` → `timestamp`, locking in the calendar date so `::date` becomes `IMMUTABLE`:
>   ```sql
>   CREATE INDEX idx_orders_created_day ON orders (((created_at AT TIME ZONE 'UTC')::date));
>   ```
> - **Cardinality & Size Trade-Off**: Because `timestamptz` (and `timestamp`) keeps microsecond precision, almost every row has a distinct key (~20 B/row in B-Tree), whereas `::date` collapses all rows per day so PG 13+ B-Tree deduplication merges them into compact posting lists (~6–7 B/row, ~2–3× smaller). Still, for general date filtering, indexing `created_at` once (or using **BRIN** on huge append-only tables) and querying with a half-open range (`created_at >= '2026-12-10 00:00:00+00' AND created_at < '2026-12-11 00:00:00+00'`) avoids maintaining a duplicate index; reserve `::date` expression indexes mainly for per-day `UNIQUE` constraints or queries locked to `::date`.

---

### 5. Production Lifecycle: Locking, Concurrent Builds & Maintenance

Creating, rebuilding, or leaving unused indexes in production directly impacts availability, lock queues, and write latency.

- **Blocking vs. Online Index Creation**:
  - `CREATE INDEX` acquires a **`SHARE` lock** on the table—concurrent `SELECT`s continue, but **all `INSERT`, `UPDATE`, and `DELETE` queries block** until the build completes.
  - `CREATE INDEX CONCURRENTLY` acquires a **`SHARE UPDATE EXCLUSIVE` lock**—concurrent `SELECT`, `INSERT`, `UPDATE`, and `DELETE` queries continue without blocking, though it still conflicts with schema changes (`ALTER TABLE`), `VACUUM`/`ANALYZE`, and another `CREATE INDEX CONCURRENTLY` on the **same table**.
    - **Why Two Table Scans & Wait Phases Are Needed**:
      1. _Phase 1 (Initial Build)_: Registers the index in `pg_index` (`indisready = false, indisvalid = false`), waits for in-flight writers to see the catalog entry, performs the **first full table scan** to build the initial index, then flips `indisready = true` so new writes start maintaining it.
      2. _Phase 2 (Catch-Up Scan)_: Waits for transactions that started _before_ `indisready = true` (and didn't update the index) to finish, then performs a **second full table scan** to insert any tuples modified during Phase 1.
      3. _Phase 3 (Snapshot Wait)_: Waits for all transactions holding snapshots older than Phase 2 to finish before marking `indisvalid = true`, ensuring an older snapshot cannot scan an index that omitted tuples deleted before Phase 2 (e.g., a row inserted after Phase 1 and deleted before Phase 2 is skipped by Scan 2's MVCC snapshot, yet must still be visible to an older `REPEATABLE READ` transaction).

      ![create_index_concurrently.jpg](./attachments/create_index_concurrently.jpg)

    - **Why It Cannot Run Inside `BEGIN ... COMMIT`**: PostgreSQL must commit each phase's catalog update (`indisready`, `indisvalid`) in separate internal transactions so other sessions can observe the index and start maintaining it mid-build. An explicit transaction block hides uncommitted catalog changes from other sessions until final commit (so migration tools like Flyway, Prisma, or Rails must disable transaction wrapping for concurrent index migrations).
    - **Operational Trade-Offs**: Two full table scans mean longer build time and higher CPU/I/O, and any **long-running transaction** in the same database (even an `IDLE IN TRANSACTION` session or slow `SELECT`/`pg_dump`) can stall the wait phases indefinitely.
  - **Invalid Index Cleanup**: If `CREATE INDEX CONCURRENTLY` fails (e.g., unique violation or deadlock), PostgreSQL leaves behind an **`INVALID`** index that still slows down writes while never being used for reads. Inspect `pg_index.indisvalid` and drop/recreate it.
- **Rebuilding Bloated Indexes Online**: Heavy `UPDATE`/`DELETE` churn fragments B-Tree pages, inflating disk footprint and evicting hot pages from `shared_buffers`.
  - **Why `VACUUM` Alone Doesn't Shrink Indexes**: `VACUUM` removes dead index entries and marks _completely empty_ pages reusable in the Free Space Map, but it does **not** merge partially empty leaf pages or return space to the OS. Sparse leaf pages (e.g., 20–40% full vs. ~90% default `fillfactor`) stay bloated until rebuilt (inspect `avg_leaf_density` via `pgstatindex()` from the `pgstattuple` extension).
  - **Blocking `REINDEX` vs. `REINDEX ... CONCURRENTLY` (PG 12+)**:
    - Plain `REINDEX INDEX` takes a **`SHARE` lock on the table** (blocking all `INSERT`/`UPDATE`/`DELETE`) and an **`ACCESS EXCLUSIVE` lock on the index** (blocking queries trying to scan it).
    - `REINDEX INDEX CONCURRENTLY` (or `REINDEX TABLE CONCURRENTLY`) takes only a **`SHARE UPDATE EXCLUSIVE` lock**—reads and writes continue unblocked, with the same constraints as `CREATE INDEX CONCURRENTLY` (cannot run inside `BEGIN ... COMMIT` and stalls on long-running transactions).
  - **How It Works (Shadow-Index Swap)**: Rather than compacting pages in place, PostgreSQL builds a fresh shadow index (`<idx_name>_ccnew`) alongside the bloated one using the same 3-phase concurrent build (2 table scans + snapshot waits), atomically swaps their catalog entries and constraint dependencies (allowing **primary key** and **`UNIQUE` constraint** indexes to rebuild online without dropping dependent foreign keys), waits for active readers to finish scanning the old index (`_ccold`), and drops it.
  - **Operational Gotchas**:
    - **Disk headroom**: Temporarily requires up to **2× index size** while the bloated index and `_ccnew` coexist.
    - **Failed rebuild cleanup**: An interrupted `REINDEX CONCURRENTLY` leaves behind an `INVALID` `<idx_name>_ccnew` (failed before swap—original index is still healthy) or `<idx_name>_ccold` (failed after swap—new index is already live). Drop the leftover `INVALID` index with `DROP INDEX CONCURRENTLY` and retry if it was `_ccnew`.

  ![reindex_index_concurrently.jpg](./attachments/reindex_index_concurrently.jpg)

- **Auditing Unused & Bloated Indexes**: Every unused index wastes disk, pollutes `shared_buffers`, generates WAL, and blocks HOT updates. Periodically audit `pg_stat_user_indexes` (after sufficient uptime to include weekly/monthly batch jobs, and never drop `UNIQUE` or foreign-key-supporting indexes without checking constraints).

```sql
-- Safe online creation, rebuild, and removal in production
CREATE INDEX CONCURRENTLY idx_orders_customer ON orders (customer_id);
REINDEX INDEX CONCURRENTLY idx_orders_customer;
DROP INDEX CONCURRENTLY idx_orders_old_unused;

-- Find INVALID indexes left behind by failed CONCURRENTLY builds
SELECT c.relname AS index_name, t.relname AS table_name
FROM pg_index i
JOIN pg_class c ON c.oid = i.indexrelid
JOIN pg_class t ON t.oid = i.indrelid
WHERE NOT i.indisvalid;

-- Audit large, rarely scanned non-unique indexes
SELECT
    s.schemaname,
    s.relname AS table_name,
    s.indexrelname AS index_name,
    s.idx_scan,
    pg_size_pretty(pg_relation_size(s.indexrelid)) AS index_size
FROM pg_stat_user_indexes s
JOIN pg_index i ON i.indexrelid = s.indexrelid
WHERE NOT i.indisunique
  AND s.idx_scan < 50
ORDER BY pg_relation_size(s.indexrelid) DESC;
```

> [!TIP]
> **Recovering from a Failed `CREATE INDEX CONCURRENTLY`**:
> Use `DROP INDEX CONCURRENTLY` followed by `CREATE INDEX CONCURRENTLY`:
>
> ```sql
> DROP INDEX CONCURRENTLY idx_orders_customer;
> CREATE INDEX CONCURRENTLY idx_orders_customer ON orders (customer_id);
> ```
>
> - **Why drop first**: A failed concurrent build leaves behind an `INVALID` catalog entry (`indisvalid = false`), so retrying `CREATE INDEX CONCURRENTLY` directly fails with `relation already exists`—and if it failed after Phase 1 (`indisready = true`), writers keep paying overhead maintaining a broken index.
> - **Why `DROP INDEX CONCURRENTLY` (not plain `DROP INDEX`)**: Plain `DROP INDEX` takes an **`ACCESS EXCLUSIVE` lock** on the table (blocking reads/writes and risking lock-queue pile-ups behind active queries); `DROP INDEX CONCURRENTLY` takes only `SHARE UPDATE EXCLUSIVE`.
> - **`UNIQUE` violation failures**: When `CREATE UNIQUE INDEX CONCURRENTLY` hits duplicate keys (either pre-existing duplicates or concurrent inserts racing during Phase 1 before uniqueness is enforced), PostgreSQL aborts with `could not create unique index ... Key (...) is duplicated` and cannot roll back the committed catalog entry—leaving an `INVALID` index behind. Because finding and deduplicating bad rows in production can take minutes or hours, **drop the `INVALID` index first** (`DROP INDEX CONCURRENTLY`) to immediately stop wasted CPU/I/O/WAL and HOT-update blocking on writes, then fix the duplicate rows, and finally re-run `CREATE UNIQUE INDEX CONCURRENTLY`.
> - **Why `DROP` + `CREATE` beats `REINDEX INDEX CONCURRENTLY` here**: While PG 12+ technically permits `REINDEX INDEX CONCURRENTLY` on an `INVALID` index, dropping first immediately frees disk space and halts write overhead instead of carrying the broken index through a shadow rebuild.
