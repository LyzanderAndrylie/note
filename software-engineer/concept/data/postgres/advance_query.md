# Advanced PostgreSQL Query Patterns & Techniques

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 13, 2026               |
| Last Updated  | Dec 14, 2026               |

## References

- [PostgreSQL Official Documentation: SELECT DISTINCT & DISTINCT ON](https://www.postgresql.org/docs/current/queries-select-lists.html#QUERIES-DISTINCT): Syntax and leading `ORDER BY` rules for row deduplication
- [PostgreSQL Official Documentation: LATERAL Subqueries](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-LATERAL): Correlated `FROM`-clause subqueries and set-returning functions
- [PostgreSQL Official Documentation: WITH Queries (Common Table Expressions)](https://www.postgresql.org/docs/current/queries-with.html): CTE materialization/inlining (PG 12+), `WITH RECURSIVE`, `SEARCH`/`CYCLE` (PG 14+), and data-modifying CTEs
- [PostgreSQL Official Documentation: Aggregate Expressions (`FILTER`)](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-AGGREGATES): Conditional aggregation with `FILTER (WHERE ...)`
- [PostgreSQL Official Documentation: GROUPING SETS, CUBE, and ROLLUP](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUPING-SETS): Multidimensional aggregation and the `GROUPING()` helper
- [PostgreSQL Official Documentation: INSERT — ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html#SQL-ON-CONFLICT): Atomic upserts, `EXCLUDED`, partial index arbiters, and conditional updates
- [mvcc.md](./mvcc.md): Snapshot isolation, tuple visibility, and concurrency control underlying CTE and upsert execution
- [indexing.md](./indexing.md): Composite B-Tree ESR column ordering, partial unique indexes, and SARGable predicates
- [explain_analyze.md](./explain_analyze.md): Diagnosing `CTE Scan`, `Sort`, `Unique`, and index-backed `LATERAL` plans
- [window_function.md](./window_function.md): Window function mechanics (`ROW_NUMBER()`, PG 15+ `RunCondition`) compared with `DISTINCT ON` and `LATERAL`
- [json.md](./json.md): Unnesting JSONB arrays via `CROSS JOIN LATERAL` and `jsonb_to_recordset()`
- [array.md](./array.md): Native array unnesting (`unnest() WITH ORDINALITY`) and `= ANY(path)` cycle detection
- [lock.md](./lock.md): `FOR UPDATE SKIP LOCKED` row-level locking semantics for concurrent worker queues

## Description

PostgreSQL extends standard ANSI SQL with high-leverage relational primitives—**`DISTINCT ON`**, **`LATERAL` joins**, **CTEs (`MATERIALIZED`, `WITH RECURSIVE`, Writable CTEs)**, **`FILTER (WHERE ...)`**, **multidimensional rollups**, and **`INSERT ... ON CONFLICT`**. These patterns eliminate procedural looping, multiple network round-trips, and heavy application-side post-processing while letting the query planner exploit indexes and single-pass execution.

## Concepts

### 1. High-Level Taxonomy of Advanced PostgreSQL Querying

Each pattern targets a distinct class of relational problems—deduplication, correlated per-row iteration, recursive graph traversal, atomic multi-table writes, single-scan pivots, and race-free upserts:

![advance_query_taxonomy.svg](./attachments/advance_query_taxonomy.svg)

---

### 2. `DISTINCT ON`: Fast First-Per-Group Deduplication ($N = 1$)

Retrieves the single "most recent", "highest", or "first encountered" row per entity without self-joins or nested window-function subqueries.

- **Mandatory `ORDER BY` Prefix Rule**: Expressions inside `DISTINCT ON (...)` **must match the leftmost expressions** of `ORDER BY` (otherwise PostgreSQL throws `ERROR: SELECT DISTINCT ON expressions must match initial ORDER BY expressions`).
- **Execution**: PostgreSQL walks rows in `ORDER BY` order through a `Unique` node—emitting the first row for each new group key and discarding subsequent rows sharing that key.
- **Indexing**: Match the `ORDER BY` with a composite B-Tree index `(customer_id, order_date DESC)` so PostgreSQL streams an `Index Scan` / `Index-Only Scan` in `O(N)` time with zero temporary `Sort` buffers.
- **Comparison vs. Window Function**: `DISTINCT ON` eliminates the nested derived table and `WindowAgg` ranking overhead; however, both `DISTINCT ON` (`Unique`) and `ROW_NUMBER() ... WHERE rn = 1` (with PG 15+ `RunCondition`) still scan every row in the group rather than skipping ahead in the index (for low-cardinality groups with millions of rows each, use `LATERAL`; see Concept 9).
- **Hard Limit**: Supports strictly **$N = 1$** row per group. For Top-2, Top-3, or Top-$N$, use `LATERAL` or window functions (see [window_function.md](./window_function.md)).

#### Interaction

```mermaid
flowchart TD
    Scan["Table Scan or Pre-Sorted Index Scan"] --> Sort["Sort Rows by (group_key ASC, sort_key DESC)"]
    Sort --> UniqueFilter{"Unique Operator:<br/>Has group_key changed?"}
    UniqueFilter -->|"Yes (First Row of Group)"| Emit["Emit Tuple to Result Set"]
    UniqueFilter -->|"No (Subsequent Rows)"| Discard["Discard Tuple"]
    Emit --> Next["Advance to Next Row"]
    Discard --> Next
    Next --> UniqueFilter
```

```sql
CREATE TABLE customer_orders (
    order_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date TIMESTAMPTZ NOT NULL,
    total_amount NUMERIC(10, 2) NOT NULL,
    order_status VARCHAR(30) NOT NULL
);

-- Index eliminating the Sort node:
CREATE INDEX idx_customer_orders_cust_date
ON customer_orders (customer_id, order_date DESC);

-- Single latest order per customer:
SELECT DISTINCT ON (customer_id)
       customer_id,
       order_id,
       order_date,
       total_amount,
       order_status
FROM customer_orders
ORDER BY customer_id, order_date DESC;

-- Equivalent standard SQL using a Window Function:
SELECT customer_id, order_id, order_date, total_amount, order_status
FROM (
    SELECT customer_id, order_id, order_date, total_amount, order_status,
           ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS rn
    FROM customer_orders
) ranked
WHERE rn = 1;
```

> [!NOTE]
> **`GENERATED ALWAYS AS IDENTITY` vs. `BY DEFAULT` vs. `SERIAL`**:
>
> - `GENERATED ... AS IDENTITY` creates a SQL-standard identity column backed by an implicit sequence strictly owned by and dropped with the column/table (unlike legacy `SERIAL`).
> - **`ALWAYS`** rejects manual ID inserts (`ERROR: cannot insert a non-DEFAULT value into column "order_id"`) unless explicitly bypassed with `OVERRIDING SYSTEM VALUE`, preventing accidental ID pollution and sequence desynchronization.
> - **`BY DEFAULT`** generates an ID only when omitted or passed `DEFAULT`, accepting manual values without error.

---

### 3. `LATERAL` Joins: Correlated Subqueries in the `FROM` Clause

Standard SQL forbids a `FROM`-clause subquery from referencing columns of preceding sibling tables. **`LATERAL`** (PostgreSQL 9.3+) lifts that restriction, acting like a parameterized **`for-each` loop**:

$$\text{For every row } r \in \text{OuterTable}, \text{ execute } \text{Subquery}(r.\text{column})$$

- **`CROSS JOIN LATERAL`** (Inner behavior): Drops outer rows when the lateral subquery returns 0 rows (equivalent to `JOIN LATERAL (...) ON true` without the `ON true` boilerplate).
- **`LEFT JOIN LATERAL ... ON true`** (Left outer behavior): Preserves outer rows when the lateral subquery returns 0 rows, filling lateral columns with `NULL` (`ON true` is required because SQL `LEFT JOIN` mandates a join predicate even when correlation lives inside the subquery).

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Outer as Outer Table (e.g., customers)
    participant Lateral as LATERAL Subquery (e.g., latest orders)
    participant Result as Output Stream

    Outer->>Lateral: Row 1: customer_id = 101
    Note over Lateral: Subquery executes: WHERE customer_id = 101<br/>ORDER BY order_date DESC LIMIT 3
    Lateral->>Result: Emits matching child rows for 101
    Outer->>Lateral: Row 2: customer_id = 102
    Note over Lateral: Subquery executes: WHERE customer_id = 102<br/>ORDER BY order_date DESC LIMIT 3
    Lateral->>Result: Emits matching child rows for 102
```

#### a. Pattern 1: Index-Backed Top-N Per Group

With an index on `orders(customer_id, order_date DESC)`, `LATERAL ... LIMIT 3` stops after reading **3 index entries per customer** ($500 \times 3 = 1{,}500$ index entries instead of scanning/sorting a 10M-row `orders` table under a window function):

```sql
SELECT c.id AS customer_id,
       c.name AS customer_name,
       recent_orders.order_id,
       recent_orders.order_date,
       recent_orders.total_amount
FROM customers c
CROSS JOIN LATERAL (
    SELECT o.order_id,
           o.order_date,
           o.total_amount
    FROM orders o
    WHERE o.customer_id = c.id
    ORDER BY o.order_date DESC
    LIMIT 3
) recent_orders;
```

**Input `customers`** (`1: Alice`, `2: Bob`, `3: Carol`) and **`orders`** (`101..104` for Alice on Nov 1/3/5/8; `201..202` for Bob on Nov 2/6):

| `customer_id` | `customer_name` | `order_id` | `order_date` | `total_amount` |
| :------------ | :-------------- | :--------- | :----------- | :------------- |
| `1`           | `Alice`         | `104`      | `2026-11-08` | `90.00`        |
| `1`           | `Alice`         | `103`      | `2026-11-05` | `15.50`        |
| `1`           | `Alice`         | `102`      | `2026-11-03` | `40.00`        |
| `2`           | `Bob`           | `202`      | `2026-11-06` | `12.00`        |
| `2`           | `Bob`           | `201`      | `2026-11-02` | `60.00`        |

_(Order `101` is dropped by `LIMIT 3` for Alice; `Carol` (`id = 3`) is excluded because `CROSS JOIN LATERAL` drops unmatched rows—switch to `LEFT JOIN LATERAL ... ON true` to retain Carol with `NULL` order columns.)_

#### b. Pattern 2: Reusing Computed Expressions Without Repeated Math

Standard SQL forbids referencing a `SELECT` column alias in sibling `SELECT` expressions or in `WHERE` (`ERROR: column "markup" does not exist`). `CROSS JOIN LATERAL (SELECT ...)` (or `(VALUES (...)) AS calc(...)`) computes derived values once for reuse across `SELECT`, `WHERE`, and `ORDER BY`:

```sql
-- INVALID in standard SQL:
-- SELECT (p.retail_price - p.cost_price) AS markup,
--        (p.retail_price * 0.10) AS tax_amount,
--        (p.retail_price + tax_amount) AS final_price  -- ERROR: column "tax_amount" does not exist
-- FROM products p WHERE markup > 15.00;                -- ERROR: column "markup" does not exist

-- CLEAN with LATERAL:
SELECT p.id, p.product_name, p.cost_price, p.retail_price,
       calc.markup, calc.tax_amount, calc.final_price
FROM products p
CROSS JOIN LATERAL (
    SELECT (p.retail_price - p.cost_price) AS markup,
           (p.retail_price * 0.10) AS tax_amount,
           (p.retail_price * 1.10) AS final_price
) calc
WHERE calc.markup > 15.00
ORDER BY calc.final_price DESC;
```

#### c. Pattern 3: Unnesting Arrays (`WITH ORDINALITY`) & JSONB Recordsets

Set-returning functions in `FROM` implicitly support `LATERAL`. Add `WITH ORDINALITY` to attach 1-based element positions (see [array.md](./array.md) and [json.md](./json.md)):

```sql
-- 1. Flatten TEXT[] while keeping 1-based tag_position
SELECT a.article_id, a.title, t.tag_name, t.tag_position
FROM articles a
CROSS JOIN LATERAL unnest(a.tags) WITH ORDINALITY AS t(tag_name, tag_position);
-- Example: article 1 tags '{"postgres","btree","performance"}' -> rows with positions 1, 2, 3

-- 2. Unpack JSONB arrays into strongly-typed columns
SELECT e.id AS event_id, item.sku, item.qty
FROM webhook_events e
CROSS JOIN LATERAL jsonb_to_recordset(e.payload->'items') AS item(sku TEXT, qty INT);
-- Example: id 101 payload '{"items":[{"sku":"A1","qty":2},{"sku":"B2","qty":5}]}' -> 2 rows (A1/2, B2/5)
```

---

### 4. Common Table Expressions (CTEs), Volatility & `WITH RECURSIVE`

CTEs define temporary named result sets scoped to a single query—supporting planner inlining/materialization hints, recursive graph traversal, and calendar spines.

#### a. CTE Inlining vs. `AS MATERIALIZED` (PostgreSQL 12+) & Function Volatility

Prior to PostgreSQL 12, every CTE acted as an optimization fence (`CTE Scan`), materializing results before outer filters ran. Starting in **PostgreSQL 12**, a CTE is **inlined by default** (allowing outer `WHERE` predicates to push down to base-table indexes) when all four conditions hold:

1. It is **non-recursive** (`WITH`, not `WITH RECURSIVE`).
2. It contains **no volatile functions** (`random()`, `clock_timestamp()`, `nextval()`, `gen_random_uuid()`).
3. It contains **no data-modifying statements** (`INSERT`, `UPDATE`, `DELETE`).
4. It is **referenced only once** in the outer query.

| Volatility                 | Guarantee                                                                      | Examples                                                          | Planner Behavior                                                            |
| :------------------------- | :----------------------------------------------------------------------------- | :---------------------------------------------------------------- | :-------------------------------------------------------------------------- |
| **`IMMUTABLE`**            | Same inputs always return the same output forever; no side effects.            | `lower()`, `abs()`, `length()`                                    | Constant-folded at plan time; allowed in expression indexes.                |
| **`STABLE`**               | Same inputs return the same output within one statement/scan; no side effects. | `now()`, `current_timestamp`, `current_date`                      | Safe to evaluate once per scan and use in index scans (`WHERE ts > now()`). |
| **`VOLATILE`** _(default)_ | Output may change per call or cause side effects.                              | `random()`, `clock_timestamp()`, `nextval()`, `gen_random_uuid()` | Re-evaluated per row; blocks constant-folding and automatic CTE inlining.   |

_(Note: `now()` is `STABLE`—returns transaction start time—while `clock_timestamp()` is `VOLATILE`—advances mid-query. Materializing a CTE with `random()` prevents referencing `score` in both `SELECT` and `WHERE` from calling `random()` twice per row.)_

```sql
-- 1. Force materialization (optimization fence; avoids repeated expensive aggregation)
WITH expensive_calculation AS MATERIALIZED (
    SELECT department_id, AVG(salary) AS avg_sal
    FROM employees
    GROUP BY department_id
)
SELECT * FROM expensive_calculation WHERE avg_sal > 80000;

-- 2. Force inlining (pushes outer WHERE user_id = 42 down to base-table index)
WITH raw_events AS NOT MATERIALIZED (
    SELECT * FROM application_logs
)
SELECT * FROM raw_events WHERE user_id = 42;

-- EXPLAIN contrast:
-- Materialized: CTE Scan on raw_events (Filter: user_id = 42) -> Seq Scan on application_logs
-- Inlined:      Index Scan using idx_application_logs_user_id (Index Cond: user_id = 42)

-- 3. Volatile function CTE: materialized by default so random() runs once per row
WITH sampled AS (
    SELECT id, random() AS score FROM users
)
SELECT score FROM sampled WHERE score < 0.1;
```

#### b. `WITH RECURSIVE`: Execution Loop & Hierarchy Traversal

A recursive CTE pairs a **Non-Recursive Anchor Term**, `UNION ALL` (preferred over `UNION` to avoid deduplication overhead), and a **Recursive Term** referencing the CTE itself. Internally, PostgreSQL drives three buffers: **Working Table (`WT`)** (current frontier only), **Intermediate Table (`IT`)** (newly matched rows), and **Result Table (`RT`)** (cumulative final output).

![recursive_cte_execution_loop.svg](./attachments/recursive_cte_execution_loop.svg)

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    manager_id INT REFERENCES employees(employee_id),
    title VARCHAR(100) NOT NULL
);

-- Walk up the management chain above employee 105 with depth and cycle guard
WITH RECURSIVE management_chain AS (
    -- Anchor Member
    SELECT employee_id, name, manager_id, title, 1 AS depth, ARRAY[employee_id] AS path
    FROM employees
    WHERE employee_id = 105

    UNION ALL

    -- Recursive Member (JOIN reads WT = previous step's frontier only)
    SELECT m.employee_id, m.name, m.manager_id, m.title, mc.depth + 1, mc.path || m.employee_id
    FROM employees m
    JOIN management_chain mc ON m.employee_id = mc.manager_id
    WHERE NOT (m.employee_id = ANY(mc.path)) -- Cycle prevention
)
SELECT depth, name, title, path
FROM management_chain
ORDER BY depth ASC;
```

**Result (`employees`: `1 Alice CEO` ← `10 Bob VP` ← `42 Carol Mgr` ← `105 Dave Sr Eng`):**

| `depth` | `name`  | `title`                   | `path`             |
| :------ | :------ | :------------------------ | :----------------- |
| `1`     | `Dave`  | `Senior Backend Engineer` | `{105}`            |
| `2`     | `Carol` | `Engineering Manager`     | `{105, 42}`        |
| `3`     | `Bob`   | `VP of Engineering`       | `{105, 42, 10}`    |
| `4`     | `Alice` | `CEO`                     | `{105, 42, 10, 1}` |

> [!TIP]
> **Cycle Prevention in Graph Queries**: Always track visited IDs via `path || next_id` with `WHERE NOT (next_id = ANY(path))`—or use PostgreSQL 14+'s SQL-standard `CYCLE employee_id SET is_cycle USING path` (and `SEARCH DEPTH FIRST` / `BREADTH FIRST`)—to prevent infinite loops on cyclic graphs.

#### c. Gapless Date Spines (`generate_series`)

Grouping an events table directly drops days with zero rows, breaking time-series charts and moving averages. Left-joining a continuous **date spine** guarantees every bucket appears with `0` (PostgreSQL builds spines in one `generate_series` call; engines lacking it use `WITH RECURSIVE`):

```sql
WITH date_spine AS (
    SELECT generate_series('2026-01-01'::date, '2026-01-31'::date, '1 day'::interval)::date AS report_date
)
SELECT ds.report_date,
       COALESCE(SUM(o.total_amount), 0.00) AS total_revenue,
       COUNT(o.order_id) AS total_orders
FROM date_spine ds
-- SARGable range join (preserves index on o.order_date, unlike o.order_date::date = ds.report_date):
LEFT JOIN customer_orders o
       ON o.order_date >= ds.report_date
      AND o.order_date <  ds.report_date + INTERVAL '1 day'
GROUP BY ds.report_date
ORDER BY ds.report_date ASC;
```

| `report_date` | `total_revenue` | `total_orders` |
| :------------ | :-------------- | :------------- |
| `2026-01-01`  | `125.00`        | `2`            |
| `2026-01-02`  | `0.00`          | `0`            |
| `2026-01-03`  | `40.00`         | `1`            |

---

### 5. Data-Modifying CTEs (Writable CTEs) & Atomic Pipelines

PostgreSQL permits `INSERT`, `UPDATE`, and `DELETE` inside CTEs paired with `RETURNING`. Every CTE and the outer statement execute **atomically in one transaction against the exact same start-of-query MVCC snapshot** (see [mvcc.md](./mvcc.md)).

![writable_cte_snapshot_pipeline.svg](./attachments/writable_cte_snapshot_pipeline.svg)

- **Pattern 1 — Atomic Move / Archiving Pipeline**: Delete expired rows and insert them into an archive table in one statement with zero race window.
- **Pattern 2 — Atomic Parent + Children Bulk Insert**: Insert an invoice header and pass its generated `invoice_id` directly to child line items without client round-trips.
- **Pattern 3 — Concurrent-Safe Worker Queue Claim (`FOR UPDATE SKIP LOCKED`)**: Combine a locking `SELECT` CTE with an outer `UPDATE ... RETURNING` to claim and transition jobs atomically (see [lock.md](./lock.md)).

```sql
-- 1. Atomic Move / Archive (Writable CTE)
WITH moved_rows AS (
    DELETE FROM user_notifications
    WHERE created_at < NOW() - INTERVAL '90 days'
    RETURNING id, user_id, message, created_at
)
INSERT INTO archived_notifications (id, user_id, message, archived_at)
SELECT id, user_id, message, NOW()
FROM moved_rows;

-- 2. Atomic Parent + Children Insert (Writable CTE)
WITH inserted_invoice AS (
    INSERT INTO invoices (customer_id, invoice_date, status)
    VALUES (99, CURRENT_DATE, 'DRAFT')
    RETURNING invoice_id
)
INSERT INTO invoice_line_items (invoice_id, item_sku, unit_price, quantity)
SELECT inserted_invoice.invoice_id, items.sku, items.price, items.qty
FROM inserted_invoice
CROSS JOIN (
    VALUES ('SKU-1001', 49.99, 2), ('SKU-2004', 19.50, 1), ('SKU-3099', 9.99, 5)
) AS items(sku, price, qty);

-- 3. Concurrent-Safe Worker Queue Claim (CTE + FOR UPDATE SKIP LOCKED)
WITH claimed_jobs AS (
    SELECT job_id
    FROM background_jobs
    WHERE status = 'QUEUED' AND run_at <= NOW()
    ORDER BY priority DESC, job_id ASC
    FOR UPDATE SKIP LOCKED
    LIMIT 5
)
UPDATE background_jobs bj
SET status = 'PROCESSING', locked_at = NOW(), worker_id = 'worker-node-04'
FROM claimed_jobs cj
WHERE bj.job_id = cj.job_id
RETURNING bj.job_id, bj.task_payload;
```

---

### 6. Conditional Aggregations: `FILTER (WHERE ...)`

ANSI SQL's `FILTER (WHERE condition)` attaches directly to any aggregate function, replacing verbose `CASE WHEN` idioms and preventing silent math bugs:

- **Semantic Correctness with `AVG`, `MIN`, `MAX`**:
  - `AVG(CASE WHEN flag THEN score ELSE 0 END)` computes $\frac{\sum \text{score}}{N_{\text{total}}}$, distorting the average with synthetic zeros.
  - `AVG(score) FILTER (WHERE flag)` ignores non-matching rows cleanly, computing $\frac{\sum \text{score}}{N_{\text{matching}}}$.
- **Single-Scan Pivot & Safe Percentage Math**:
  - `100.0 * COUNT(*) FILTER (...)`: Promotes `bigint` to `numeric` _before_ division (avoiding PostgreSQL integer division where `3 / 100 = 0`) and satisfies two-argument `ROUND(numeric, 2)`.
  - `NULLIF(COUNT(*), 0)`: Turns potential division-by-zero errors on empty inputs into `NULL`.

```sql
-- Clean modern FILTER vs. legacy CASE WHEN:
SELECT department_id,
       COUNT(*) FILTER (WHERE is_active = true) AS active_users,
       SUM(salary) FILTER (WHERE role = 'ADMIN') AS admin_payroll
FROM employees
GROUP BY department_id;

-- Single-scan analytical pivot across multiple statuses:
SELECT DATE_TRUNC('month', transaction_date) AS month,
       COUNT(*) AS total_transactions,
       SUM(amount) AS gross_volume,
       SUM(amount) FILTER (WHERE status = 'SETTLED') AS settled_volume,
       SUM(amount) FILTER (WHERE status = 'REFUNDED') AS refunded_volume,
       ROUND(
           100.0 * COUNT(*) FILTER (WHERE status = 'FAILED') / NULLIF(COUNT(*), 0),
           2
       ) AS failure_rate_pct
FROM transactions
WHERE transaction_date >= '2026-01-01'
GROUP BY DATE_TRUNC('month', transaction_date)
ORDER BY month DESC;
```

---

### 7. Multidimensional Aggregations: `GROUPING SETS`, `ROLLUP` & `CUBE`

Compute detail rows, subtotals, and grand totals in a single table scan instead of chaining separate `UNION ALL` queries.

![multidimensional_aggregation_rollup.svg](./attachments/multidimensional_aggregation_rollup.svg)

| Construct           | Combinations Generated                        | Example for `(A, B)`     | Best Use Case                                        |
| :------------------ | :-------------------------------------------- | :----------------------- | :--------------------------------------------------- |
| **`GROUPING SETS`** | Explicitly listed subsets only                | `((A), (B))`             | Custom non-hierarchical summary reports              |
| **`ROLLUP`**        | Hierarchical prefixes ($N + 1$ combinations)  | `((A, B), (A), ())`      | Drill-downs (Year → Quarter → Month, Region → Cat)   |
| **`CUBE`**          | All mathematical combinations ($2^N$ subsets) | `((A, B), (A), (B), ())` | Cross-tabulations and OLAP multidimensional analysis |

- **`GROUPING(col)` Helper**: Subtotal/grand-total rows fill rolled-up columns with `NULL`. `GROUPING(col)` returns **`0`** when `col` is part of the grouping row (even if the actual data value is `NULL`) and **`1`** when `col` was aggregated away into a subtotal.

```sql
SELECT
    CASE WHEN GROUPING(region) = 1 THEN '--- ALL REGIONS ---'
         ELSE COALESCE(region, '(Unknown Region)') END AS region,
    CASE WHEN GROUPING(product_category) = 1 THEN '--- ALL CATEGORIES ---'
         ELSE COALESCE(product_category, '(Uncategorized)') END AS category,
    GROUPING(region) AS is_region_subtotal,
    GROUPING(product_category) AS is_category_subtotal,
    SUM(sales_amount) AS total_sales
FROM regional_sales
GROUP BY ROLLUP (region, product_category)
ORDER BY GROUPING(region), region, GROUPING(product_category), category;
```

**Input `regional_sales`**: `(North, Electronics, 500)`, `(North, Furniture, 300)`, `(North, NULL, 100)`, `(South, Electronics, 400)`.

| `region`              | `category`               | `is_region_subtotal` | `is_category_subtotal` | `total_sales` |
| :-------------------- | :----------------------- | :------------------- | :--------------------- | :------------ |
| `North`               | `(Uncategorized)`        | `0`                  | `0`                    | `100`         |
| `North`               | `Electronics`            | `0`                  | `0`                    | `500`         |
| `North`               | `Furniture`              | `0`                  | `0`                    | `300`         |
| `North`               | `--- ALL CATEGORIES ---` | `0`                  | `1`                    | `900`         |
| `South`               | `Electronics`            | `0`                  | `0`                    | `400`         |
| `South`               | `--- ALL CATEGORIES ---` | `0`                  | `1`                    | `400`         |
| `--- ALL REGIONS ---` | `--- ALL CATEGORIES ---` | `1`                  | `1`                    | `1300`        |

_(Using bare `COALESCE(product_category, '--- ALL CATEGORIES ---')` without checking `GROUPING(product_category) = 1` would mislabel the natural `NULL` row `total_sales = 100` as a subtotal.)_

---

### 8. Atomic Upserts: `INSERT ... ON CONFLICT`

Provides race-free upsert (`DO UPDATE`) or idempotent ignore (`DO NOTHING`) without explicit table locks.

- **`EXCLUDED` Pseudo-Record**: Holds the proposed row values from the `INSERT` payload when a unique conflict triggers `DO UPDATE`.
- **Conflict Targets**: Accepts a named constraint (`ON CONSTRAINT ...`), column list (`(user_id, metric_date)`), or a **partial unique index**—for partial indexes, the conflict target **must explicitly repeat the index's exact `WHERE` predicate**.
- **Conditional `WHERE` Guard in `DO UPDATE`**: Prevents out-of-order or stale writes (e.g., `WHERE EXCLUDED.updated_at > target.updated_at`).

```sql
-- 1. Atomic counter accumulation using EXCLUDED
INSERT INTO user_daily_metrics (user_id, metric_date, login_count, points_earned)
VALUES (101, CURRENT_DATE, 1, 50)
ON CONFLICT (user_id, metric_date)
DO UPDATE SET
    login_count   = user_daily_metrics.login_count + EXCLUDED.login_count,
    points_earned = user_daily_metrics.points_earned + EXCLUDED.points_earned,
    updated_at    = NOW();

-- 2. Targeting a partial unique index (must repeat exact WHERE predicate)
CREATE UNIQUE INDEX idx_users_active_email ON users (email) WHERE deleted_at IS NULL;

INSERT INTO users (email, full_name, deleted_at)
VALUES ('alice@example.com', 'Alice Smith', NULL)
ON CONFLICT (email) WHERE deleted_at IS NULL
DO UPDATE SET full_name = EXCLUDED.full_name;

-- 3. Idempotency / stale-write guard in DO UPDATE
INSERT INTO order_shipments (order_id, tracking_number, status_code, updated_at)
VALUES (501, 'TRK-98210', 3, '2026-09-13 14:00:00+00')
ON CONFLICT (order_id)
DO UPDATE SET
    tracking_number = EXCLUDED.tracking_number,
    status_code     = EXCLUDED.status_code,
    updated_at      = EXCLUDED.updated_at
WHERE EXCLUDED.updated_at > order_shipments.updated_at;
```

---

### 9. Choosing the Right Top-$N$ Per Group Strategy

Select among `DISTINCT ON`, Window Functions (`ROW_NUMBER`), and `LATERAL ... LIMIT N` based on $N$, group cardinality, and available indexes:

| Criterion                                                          | `DISTINCT ON (...)`                      | Window Function (`ROW_NUMBER`)                             | `LATERAL` Join with `LIMIT N`                       |
| :----------------------------------------------------------------- | :--------------------------------------- | :--------------------------------------------------------- | :-------------------------------------------------- |
| **Supported $N$**                                                  | Strictly $N = 1$                         | Any $N \ge 1$                                              | Any $N \ge 1$                                       |
| **SQL Portability**                                                | PostgreSQL proprietary                   | ANSI SQL standard                                          | ANSI SQL:2008 standard                              |
| **Index Exploitation**                                             | Composite `(grp, sort DESC)` avoids sort | Scans/sorts all rows (PG 15+ `RunCondition` stops ranking) | True per-group index probe stopping after $N$ rows  |
| **High Group Cardinality (e.g., 1M groups, few rows each)**        | Very Fast (single index/sort pass)       | Moderate                                                   | Moderate (1M nested index probes)                   |
| **Low Group Cardinality, Huge Rows (e.g., 50 groups × 500k rows)** | Slow (scans full index/table)            | Slow (scans all 25M rows)                                  | **Blazing Fast** ($50 \times N$ index entries only) |

#### Interaction

```mermaid
flowchart TD
    Start["Goal: Fetch Top-N records per category"] --> CheckN{"Is N strictly equal to 1?"}

    CheckN -->|"Yes"| CheckGroups1{"Are there many groups<br/>and an existing composite index?"}
    CheckGroups1 -->|"Yes"| UseDistinct["Use DISTINCT ON (...)<br/>Cleanest syntax, single pre-sorted index pass"]
    CheckGroups1 -->|"No"| CheckCard{"Check Category Table Cardinality"}

    CheckN -->|"No (N > 1)"| CheckCard

    CheckCard --> Q_Card{"Small/moderate distinct list of categories<br/>with huge volume of child rows per category?"}

    Q_Card -->|"Yes"| UseLateral["Use CROSS JOIN LATERAL with LIMIT N<br/>Index-backed: reads only N rows per category"]
    Q_Card -->|"No"| UseWindow["Use ROW_NUMBER() OVER (PARTITION BY ...)<br/>General-purpose standard SQL approach"]
```
