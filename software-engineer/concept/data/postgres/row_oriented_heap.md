# PostgreSQL Row-Oriented Heap Storage

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 12, 2026               |
| Last Updated  | Dec 13, 2026               |

## References

- [PostgreSQL Official Documentation: Database Physical Storage](https://www.postgresql.org/docs/current/storage.html): Table heap files, `$PGDATA/base` layout, 1 GB segments, and auxiliary forks (FSM, VM)
- [PostgreSQL Official Documentation: Database Page Layout](https://www.postgresql.org/docs/current/storage-page-layout.html): 8 KB page structure, `PageHeaderData`, line pointers (`ItemIdData`), tuple layout, and `ctid`
- [PostgreSQL Official Documentation: TOAST](https://www.postgresql.org/docs/current/storage-toast.html): Automatic compression and out-of-line storage for oversized column values (> ~2 KB)
- [PostgreSQL Official Documentation: Memory & Buffer Configuration](https://www.postgresql.org/docs/current/runtime-config-resource.html#RUNTIME-CONFIG-RESOURCE-MEMORY): `shared_buffers`, background writer, and checkpointer flush mechanics
- [indexing.md](./indexing.md): How secondary indexes reference heap `ctid`s, Visibility Map index-only scans, and HOT updates
- [mvcc.md](./mvcc.md): 23-byte heap tuple headers (`xmin`/`xmax`/`t_ctid`), version chains, snapshots, and `VACUUM`
- [explain_analyze.md](./explain_analyze.md): Measuring 8 KB heap page hits and disk reads via `EXPLAIN (ANALYZE, BUFFERS)`
- [introduction.md](../bigquery/introduction.md): OLTP row-oriented heap vs. OLAP BigQuery Capacitor columnar architecture

## Description

In database internals, a **heap** is an unordered on-disk collection of fixed-size **8 KB pages** storing complete table rows (tuples) — not the RAM allocation heap (`malloc` / heap vs. stack). PostgreSQL's row-oriented heap solves fast transactional (`INSERT`, `UPDATE`, point `SELECT *`) access without the write overhead of maintaining physical primary-key sort order on disk.

## Concepts

### 1. Unordered Heap Files on Disk (Not the RAM Heap)

Unlike clustered storage engines that physically sort rows by primary key on disk (e.g., MySQL InnoDB's clustered B-Tree), PostgreSQL places each new row into any page with sufficient free space.

- **No Physical Ordering**: Rows have no guaranteed sequential order on disk; all indexes—including primary keys—are separate secondary structures pointing into the heap (see [indexing.md](./indexing.md)).
- **On-Disk Layout**: Stored under `$PGDATA/base/<database_oid>/<relfilenode>` and split into **1 GB file segments** (`<relfilenode>`, `<relfilenode>.1`, `<relfilenode>.2`, ...) to stay within OS filesystem limits.
- **Companion Storage Forks**:
  - **Free Space Map (`_fsm`)**: Tracks available free bytes per 8 KB heap page so `INSERT` and `UPDATE` quickly locate a page with room.
  - **Visibility Map (`_vm`)**: Tracks whether all tuples on a page are visible to all transactions (`all-visible`) or frozen (`all-frozen`), enabling `Index-Only Scan` and faster `VACUUM`.

```sql
-- Inspect a table's on-disk heap file path and fork sizes
SELECT
  pg_relation_filepath('users') AS heap_path,
  pg_size_pretty(pg_relation_size('users', 'main')) AS heap_size,
  pg_size_pretty(pg_relation_size('users', 'fsm')) AS fsm_size,
  pg_size_pretty(pg_relation_size('users', 'vm')) AS vm_size;
```

### 2. Anatomy of an 8 KB Heap Page & Physical Addressing (`ctid`)

PostgreSQL divides every heap file into fixed **8 KB (8,192 bytes)** blocks called **Pages**, packing all inline column values of each row (tuple) sequentially inside the page.

![heap_page_layout.svg](./attachments/heap_page_layout.svg)

| Page Region           | Size / Growth          | Role                                                                                                                       |
| :-------------------- | :--------------------- | :------------------------------------------------------------------------------------------------------------------------- |
| **Page Header**       | 24 bytes (fixed top)   | Stores WAL `LSN`, optional page `Checksum`, `pd_lower` (end of line pointers), and `pd_upper` (start of tuples).           |
| **Line Pointers**     | 4 bytes each, downward | `ItemIdData` slots mapping logical `item_offset` (1, 2, 3...) to a tuple's byte offset and length within the page.         |
| **Free Space**        | Shrinks from both ends | Unallocated gap between `pd_lower` and `pd_upper`; new inserts consume space from both sides until the page fills.         |
| **Tuples (Row Data)** | Variable, upward       | 23-byte MVCC tuple header (see [mvcc.md](./mvcc.md)) followed by null bitmap and packed column values stored sequentially. |

- **Why Line Pointers Exist**: Because indexes point to the **line pointer slot** rather than a raw byte offset, PostgreSQL can defragment/compact tuples inside a page (e.g., during HOT pruning or `VACUUM`) without updating external indexes.
- **Physical Row Identifier (`ctid`)**: A 6-byte pair `(page_number, item_offset)` — 0-based 32-bit block number and 1-based 16-bit line pointer index. When a B-Tree index matches a key, it reads the `ctid` (e.g., `(42, 3)`) and instructs PostgreSQL: _"Fetch page #42, then read line pointer #3."_
- **Oversized Columns (`TOAST`)**: Individual variable-length values exceeding ~2 KB (`TOAST_TUPLE_THRESHOLD`) are compressed and/or moved out-of-line into a separate TOAST table, leaving an 18-byte pointer in the heap tuple.

> [!WARNING]
> Never store `ctid` as a durable primary key in application code. Because PostgreSQL performs non-in-place MVCC updates, any `UPDATE`, `VACUUM FULL`, or `CLUSTER` assigns a new physical `ctid` to the row.

```sql
-- Observe a row's physical (page_number, item_offset) before and after an UPDATE
SELECT ctid, id, age FROM users WHERE id = 1;
-- Example output: (42, 3) | 1 | 30

UPDATE users SET age = 31 WHERE id = 1;
SELECT ctid, id, age FROM users WHERE id = 1;
-- Example output: (42, 4) | 1 | 31  (new tuple slot; old version remains until VACUUM)
```

### 3. Buffer Pool I/O Lifecycle (`shared_buffers`)

PostgreSQL cannot execute CPU instructions directly on raw disk blocks; every read and write operates on 8 KB pages pinned in **`shared_buffers`** (PostgreSQL's shared-memory buffer pool).

- **Disk to Memory (Page-Granular I/O)**: Reading even a single 4-byte column requires loading the **entire 8 KB page** from disk (or the OS page cache) into `shared_buffers`.
- **Execution in RAM**: The query executor pins the page in `shared_buffers`, checks MVCC visibility on the tuple header, and extracts requested column values in memory.
- **Dirty Pages & Asynchronous Flush**: `INSERT`, `UPDATE`, and `DELETE` modify pages in `shared_buffers`, mark them **dirty**, and flush corresponding **WAL** records on commit for durability. The **background writer** (`bgwriter`) and **checkpointer** flush dirty pages back to the heap file asynchronously so client commits stay fast.

#### Interaction

```mermaid
sequenceDiagram
    participant Exec as Query Executor
    participant Buf as shared_buffers (RAM)
    participant WAL as WAL (Disk)
    participant Bg as bgwriter / checkpointer
    participant Disk as Heap File (8 KB Pages)

    Exec ->> Buf: Request page #42 (ctid = (42, 3))
    alt Cache miss
        Buf ->> Disk: Read full 8 KB page #42
        Disk -->> Buf: Return 8 KB page
    end
    Buf -->> Exec: Pin page & extract tuple #3 columns

    Exec ->> Buf: Modify tuple in page #42 (mark dirty)
    Exec ->> WAL: Flush WAL record on COMMIT
    Bg ->> Buf: Scan dirty buffers asynchronously
    Bg ->> Disk: Flush dirty 8 KB page #42 to disk
```

```sql
-- Inspect 8 KB page cache hits vs. disk reads for a query
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, age FROM users WHERE id = 1;
-- shared hit=N  -> pages already in shared_buffers (RAM)
-- shared read=M -> 8 KB pages fetched from OS page cache / disk
```

### 4. Architectural Contrast: Row-Oriented Heap vs. BigQuery Columnar (Capacitor)

Row-oriented storage excels at OLTP single-row lookups (`SELECT * WHERE id = $1`) because one 8 KB page fetch returns all inline columns at once, but incurs heavy I/O waste on wide analytical aggregations.

Consider a `users` table with **10,000,000 rows** and **50 columns** (including heavy text/JSON fields such as `bio`, `address`, and `json_metadata`):

```sql
SELECT AVG(age) FROM users;
```

| Dimension                | PostgreSQL (Row-Oriented Heap)                                                              | BigQuery (Columnar — Capacitor on Colossus)                                                  |
| :----------------------- | :------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------- |
| **Physical Layout**      | All inline columns of a row packed into 8 KB heap pages                                     | Each column stored in independent, compressed file blocks on Google Colossus (no heap pages) |
| **`AVG(age)` I/O Scope** | Without a covering index, must scan **every 8 KB heap page** into `shared_buffers`          | Reads **only the `age` column blocks**; skips the other 49 columns at disk, network, and RAM |
| **Unrequested Data**     | Pulls gigabytes of unrequested inline text/strings/JSON across storage bus and memory cache | Zero I/O for unreferenced columns; minimal scan volume and near-zero query cost              |
| **Best Workload**        | OLTP point reads/writes touching full rows (`SELECT *`, `INSERT`, `UPDATE`)                 | OLAP aggregations over millions–billions of rows touching few columns                        |

- **PostgreSQL Caveat**: Even for a 4-byte integer like `age`, every inline column shares the same 8 KB heap page (`Seq Scan` reads them all; only out-of-line TOAST chunks > ~2 KB are skipped unless selected, or a covering index enables an `Index-Only Scan`).
- **BigQuery Compression**: Storing identical column types contiguously on Colossus enables aggressive per-column compression (dictionary, RLE, frame-of-reference) alongside column pruning (see [introduction.md](../bigquery/introduction.md)).
