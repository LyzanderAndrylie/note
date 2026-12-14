# PostgreSQL Window Functions: Architecture, Mechanics & Practical Guide

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 13, 2026               |
| Last Updated  | Dec 14, 2026               |

## References

- [PostgreSQL Official Documentation: Window Functions (Tutorial)](https://www.postgresql.org/docs/current/tutorial-window.html): Core window function concepts, `PARTITION BY`, and `ORDER BY` semantics
- [PostgreSQL Official Documentation: Window Function Calls & Framing](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS): Complete `OVER (...)` syntax, `ROWS`/`RANGE`/`GROUPS` frames, `EXCLUDE` options, and named `WINDOW` clauses
- [PostgreSQL Official Documentation: Built-in Window Functions](https://www.postgresql.org/docs/current/functions-window.html): Full catalog of ranking and navigation/value functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`, `NTH_VALUE`)
- [advance_query.md](./advance_query.md): Comparing window functions against `DISTINCT ON` and `LATERAL` joins for Top-N per group
- [indexing.md](./indexing.md): Composite B-Tree index design `(PARTITION BY, ORDER BY)` to eliminate `Sort` nodes
- [explain_analyze.md](./explain_analyze.md): Reading `WindowAgg`, `Sort`, and `external merge Disk` spills in `EXPLAIN (ANALYZE, BUFFERS)`

## Description

**PostgreSQL Window Functions** (`OVER (...)`) compute rankings, running totals, moving averages, and cross-row lookups across a related slice of rows while preserving every individual input row's identity and granularity. They solve analytical and time-series queries that would otherwise require destructive `GROUP BY` collapsing, expensive self-joins, or application-side post-processing.

## Concepts

### 1. Core Paradigm: `GROUP BY` vs. Window Functions & Execution Order

Unlike `GROUP BY`, which collapses multiple rows sharing identical grouping keys into a single summary tuple, a window function appends its computed value as an extra column on every row without losing original columns or granularity.

![window_vs_group_by.svg](./attachments/window_vs_group_by.svg)

- **SQL Logical Execution Order**: Window functions evaluate at **Step 5**—strictly _after_ `FROM`/`JOIN` (Step 1), `WHERE` (Step 2), `GROUP BY` (Step 3), and `HAVING` (Step 4), and _before_ `SELECT` projection, `DISTINCT`, `ORDER BY`, and `LIMIT`.

![sql_logical_execution_order.svg](./attachments/sql_logical_execution_order.svg)

> [!IMPORTANT]
> **Why Window Functions Are Illegal in `WHERE` and `HAVING`**:
> Because `WINDOW` (Step 5) runs _after_ `WHERE` (Step 2) and `HAVING` (Step 4), `SELECT * FROM sales WHERE ROW_NUMBER() OVER (...) = 1;` fails with:
>
> ```text
> ERROR: window functions are not allowed in WHERE
> ```
>
> Always wrap the window calculation inside a **subquery** or **CTE** and filter on the computed alias in the outer query.

---

### 2. Anatomy of the `OVER (...)` Clause, Framing & Named Windows

The `OVER` clause defines the window of rows visible to the function for each current row:

```sql
function_name([expression, ...]) OVER (
    [existing_window_name]
    [PARTITION BY partition_expression, ...]
    [ORDER BY sort_expression [ASC | DESC] [NULLS { FIRST | LAST }], ...]
    [frame_clause]
)

-- frame_clause:
-- { ROWS | RANGE | GROUPS } frame_start [frame_exclusion]
-- { ROWS | RANGE | GROUPS } BETWEEN frame_start AND frame_end [frame_exclusion]
```

- **`PARTITION BY` (Division)**: Splits the intermediate result set into independent partitions evaluated without crossing boundaries; omitting it treats the entire result set as one partition.
- **`ORDER BY` (Sequencing & Framing Trigger)**: Defines row sequence within each partition (essential for ranking and `LAG`/`LEAD`) and **implicitly changes the effective default window frame**.
- **Named Windows (`WINDOW` Clause)**: Placed directly before `ORDER BY` to reuse identical window definitions cleanly across multiple functions:

```sql
SELECT
    id,
    department,
    salary,
    AVG(salary) OVER w AS avg_dept_sal,
    MAX(salary) OVER w AS max_dept_sal,
    MIN(salary) OVER w AS min_dept_sal,
    RANK() OVER w AS dept_rank
FROM employees
WINDOW w AS (PARTITION BY department ORDER BY salary DESC);
```

#### a. Frame Modes, Boundaries & Exclusions

A frame narrows a partition to a sliding subset relative to the current row:

| Frame Mode              | Definition                                                  | Peer Handling                                                                      |
| :---------------------- | :---------------------------------------------------------- | :--------------------------------------------------------------------------------- |
| **`ROWS`**              | Physical row count offsets relative to the current row.     | Does not group ties; evaluates exact physical row counts regardless of duplicates. |
| **`RANGE`**             | Logical value offsets based on the `ORDER BY` column.       | Groups peer rows (rows sharing identical `ORDER BY` values).                       |
| **`GROUPS`** _(PG 11+)_ | Offsets in terms of peer groups (sets of identical values). | Moves by groups of ties rather than individual rows.                               |

- **Frame Boundaries**: `UNBOUNDED PRECEDING` (first row of partition), `n PRECEDING`, `CURRENT ROW` (current row, or all peers in `RANGE` mode), `n FOLLOWING`, `UNBOUNDED FOLLOWING` (last row of partition).
- **Frame Exclusions (`EXCLUDE`, PostgreSQL 11+)**:
  - `EXCLUDE CURRENT ROW`: Omits the current row from the frame.
  - `EXCLUDE GROUP`: Omits the current row and all peers sharing its `ORDER BY` value.
  - `EXCLUDE TIES`: Keeps the current row but omits peer rows sharing its value.
  - `EXCLUDE NO OTHERS`: Default; excludes nothing.

![window_frame_boundaries.svg](./attachments/window_frame_boundaries.svg)

#### b. The Default Frame Trap (`LAST_VALUE` & `NTH_VALUE`)

> [!WARNING]
> **Implicit Default Frame Behavior**:
>
> - **Without `ORDER BY`** (`OVER ()` or `OVER (PARTITION BY dept)`): Default frame is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. Because all rows are peers without an `ORDER BY`, this covers the **entire partition**.
> - **With `ORDER BY`** (`OVER (ORDER BY created_at)`): Default frame is still **`RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`**, which stops at the current row (or its last peer).
>
> Consequently, `LAST_VALUE(col) OVER (ORDER BY col)` returns the **current row's value** (not the partition's last value) unless you explicitly extend the frame to `UNBOUNDED FOLLOWING`. (The same applies to `NTH_VALUE(col, n)`, which returns `NULL` for rows before the `n`-th row under the default frame.)

```sql
-- Correct usage of LAST_VALUE across the entire partition:
LAST_VALUE(salary) OVER (
    PARTITION BY department
    ORDER BY salary
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
)
```

---

### 3. Window Function Catalog: Ranking, Navigation & Aggregates

PostgreSQL window functions fall into three categories: **Ranking**, **Value/Navigation**, and **Aggregate Window Functions**.

#### a. Ranking Functions

| Function                 | Return Type        | Tie Handling                      | Sequence Behavior       | Formula / Semantics                                                             |
| :----------------------- | :----------------- | :-------------------------------- | :---------------------- | :------------------------------------------------------------------------------ |
| **`ROW_NUMBER()`**       | `bigint`           | Arbitrary tie-breaker             | No gaps (1, 2, 3, 4, 5) | Unique sequential integer starting at 1 within each partition.                  |
| **`RANK()`**             | `bigint`           | Identical rank for ties           | Gaps (1, 2, 2, 4, 5)    | Rank of current row with gaps equal to tie count.                               |
| **`DENSE_RANK()`**       | `bigint`           | Identical rank for ties           | No gaps (1, 2, 2, 3, 4) | Rank of current row with no gaps between distinct values.                       |
| **`PERCENT_RANK()`**     | `double precision` | Identical value for ties          | Normalized (0.0 to 1.0) | $\frac{\text{rank} - 1}{\text{total\_rows} - 1}$ (`0` if partition has 1 row).  |
| **`CUME_DIST()`**        | `double precision` | Identical value for ties          | Cumulative distribution | $\frac{\text{count of rows preceding or peer to current}}{\text{total\_rows}}$. |
| **`NTILE(num_buckets)`** | `integer`          | Distributes as evenly as possible | Sequential bucket IDs   | Divides partition rows into `num_buckets` ranked buckets (e.g., quartiles).     |

Given four employees with salaries `[$100k, $90k, $90k, $80k]`:

```sql
SELECT
    name, salary,
    ROW_NUMBER()   OVER (ORDER BY salary DESC) AS row_num,
    RANK()         OVER (ORDER BY salary DESC) AS rnk,
    DENSE_RANK()   OVER (ORDER BY salary DESC) AS dense_rnk,
    PERCENT_RANK() OVER (ORDER BY salary DESC) AS pct_rnk
FROM salaries;
```

| Name    | Salary | `row_num` | `rnk` | `dense_rnk` | `pct_rnk` |
| :------ | :----- | :-------- | :---- | :---------- | :-------- |
| Alice   | \$100k | 1         | 1     | 1           | 0.00      |
| Bob     | \$90k  | 2         | 2     | 2           | 0.33      |
| Charlie | \$90k  | 3         | 2     | 2           | 0.33      |
| Dave    | \$80k  | 4         | 4     | 3           | 1.00      |

#### b. Value & Navigation Functions

Retrieve values from adjacent or distant rows in the partition without self-joins:

| Function            | Signature                           | Semantics                                                                                                                          |
| :------------------ | :---------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------- |
| **`LAG()`**         | `LAG(expr [, offset [, default]])`  | Evaluates `expr` at `offset` rows before the current row in the partition (default offset `1`, fallback `NULL`).                   |
| **`LEAD()`**        | `LEAD(expr [, offset [, default]])` | Evaluates `expr` at `offset` rows after the current row in the partition (default offset `1`, fallback `NULL`).                    |
| **`FIRST_VALUE()`** | `FIRST_VALUE(expr)`                 | Evaluates `expr` at the first row of the window frame.                                                                             |
| **`LAST_VALUE()`**  | `LAST_VALUE(expr)`                  | Evaluates `expr` at the last row of the window frame _(requires explicit frame clause to see past `CURRENT ROW`)_.                 |
| **`NTH_VALUE()`**   | `NTH_VALUE(expr, n)`                | Evaluates `expr` at the `n`-th row of the window frame (1-indexed; requires explicit frame clause if `n` lies past `CURRENT ROW`). |

#### c. Aggregate Functions as Window Functions

Any built-in or user-defined aggregate (`SUM`, `AVG`, `MIN`, `MAX`, `COUNT`, `STRING_AGG`, `JSONB_AGG`) works as a window function when paired with `OVER (...)`:

```sql
SELECT
    trans_date,
    amount,
    -- Running balance from the start of the account to today:
    SUM(amount) OVER (
        PARTITION BY account_id
        ORDER BY trans_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_balance,
    -- 7-day rolling average (physical 7-row moving average):
    AVG(amount) OVER (
        PARTITION BY account_id
        ORDER BY trans_date
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) AS rolling_avg_7day
FROM transactions;
```

---

### 4. Query Execution Engine Internals (`WindowAgg`, `tuplestore` & `RunCondition`)

PostgreSQL compiles window expressions into one or more **`WindowAgg`** executor nodes fed by strictly ordered tuples (`PARTITION BY`, then `ORDER BY`).

![window_execution_pipeline.svg](./attachments/window_execution_pipeline.svg)

- **Sorting & Streaming**: If no matching index provides `(PARTITION BY, ORDER BY)` order, PostgreSQL inserts a `Sort` (or `Incremental Sort`) node before `WindowAgg`. As sorted tuples stream in, `WindowAgg` resets its state whenever the `PARTITION BY` key changes.
- **Memory (`work_mem` vs. `tuplestore`)**: `WindowAgg` buffers partition/frame tuples in a **`tuplestore`** to support forward/backward access (`LAG`, `LEAD`, `LAST_VALUE`, sliding frames). Partitions fitting within **`work_mem`** stay in RAM; oversized partitions spill to temporary disk files (`pgsql_tmp`), sharply degrading latency.
- **Multi-Window Chaining**: Multiple window functions with _different_ `PARTITION BY` or `ORDER BY` specs force PostgreSQL to chain extra `Sort` + `WindowAgg` passes. Harmonize window clauses (e.g., via a shared `WINDOW w`) so PostgreSQL computes them in a single `WindowAgg` pass.

```text
QUERY PLAN
-------------------------------------------------------------------------------------------------------------------------
WindowAgg  (cost=120.50..180.00 rows=2500 width=36) (actual time=1.215..2.840 rows=2500 loops=1)
  ->  Sort  (cost=120.50..126.75 rows=2500 width=28) (actual time=1.190..1.350 rows=2500 loops=1)
        Sort Key: department, salary DESC
        Sort Method: quicksort  Memory: 195kB
        ->  Seq Scan on employees  (cost=0.00..35.00 rows=2500 width=28) (actual time=0.012..0.450 rows=2500 loops=1)
Planning Time: 0.125 ms
Execution Time: 3.120 ms
```

- **PostgreSQL 15+ `RunCondition` Pushdown**: For Top-N queries filtering monotonic window functions (`ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`) with an outer `<= N`, `< N`, or `= 1` predicate, PG 15+ pushes a **`RunCondition`** directly into `WindowAgg`—immediately skipping remaining rows in a partition once the threshold is exceeded instead of ranking every row:

```sql
WITH ranked AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rn
    FROM employees
)
SELECT * FROM ranked WHERE rn <= 3;

-- EXPLAIN output (PostgreSQL 15+):
-- ->  WindowAgg  (cost=120.50..180.00 rows=100 width=36)
--       RunCondition: (row_number() OVER (?) <= 3)
```

---

### 5. Production Patterns & Real-World Use Cases

#### a. Deduplication & Top-N Per Category

Retrieve the most recent order per customer using `ROW_NUMBER()` with a deterministic tie-breaker (`order_id DESC`) so identical timestamps always yield reproducible output (see [advance_query.md](./advance_query.md) for when `DISTINCT ON` or `LATERAL` is faster):

```sql
WITH ranked_orders AS (
    SELECT
        order_id,
        customer_id,
        order_date,
        total_amount,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id
            ORDER BY order_date DESC, order_id DESC
        ) AS row_num
    FROM orders
)
SELECT
    order_id,
    customer_id,
    order_date,
    total_amount
FROM ranked_orders
WHERE row_num = 1;
```

#### b. Financial Ledger Running Balances & Rolling Averages

Combine a cumulative running sum (`ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`) with a full-partition lifetime aggregate (`OVER (PARTITION BY account_id)`), or compute a 7-row moving average:

```sql
-- Running ledger balance + lifetime volume per account
SELECT
    transaction_id,
    account_id,
    transaction_time,
    amount,
    SUM(amount) OVER (
        PARTITION BY account_id
        ORDER BY transaction_time
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS current_balance,
    SUM(ABS(amount)) OVER (
        PARTITION BY account_id
    ) AS total_lifetime_volume
FROM account_transactions
ORDER BY account_id, transaction_time;

-- 7-day rolling moving average (current day + 6 preceding rows)
SELECT
    sale_date,
    daily_revenue,
    ROUND(
        AVG(daily_revenue) OVER (
            ORDER BY sale_date
            ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
        ), 2
    ) AS rolling_avg_7day
FROM daily_sales_summary;
```

#### c. Period-over-Period Delta Analysis (MoM / DoD)

Compare each month's revenue against the previous month with `LAG()` and guard division with `NULLIF(..., 0)`:

```sql
WITH monthly_metrics AS (
    SELECT
        DATE_TRUNC('month', order_date)::DATE AS sales_month,
        SUM(total_amount) AS revenue
    FROM orders
    GROUP BY DATE_TRUNC('month', order_date)
)
SELECT
    sales_month,
    revenue,
    LAG(revenue, 1) OVER (ORDER BY sales_month) AS prev_month_revenue,
    ROUND(
        (revenue - LAG(revenue, 1) OVER (ORDER BY sales_month))
        / NULLIF(LAG(revenue, 1) OVER (ORDER BY sales_month), 0) * 100.0,
        2
    ) AS mom_growth_percentage
FROM monthly_metrics
ORDER BY sales_month;
```

#### d. Gaps and Islands (Consecutive Streaks / Sessionization)

Group consecutive login dates (e.g., `[2026-03-01, 2026-03-02, 2026-03-03, 2026-03-05]` → island 1: days 1–3, island 2: day 5) by subtracting `ROW_NUMBER() * INTERVAL '1 day'` from `login_day`—producing a constant anchor timestamp for every contiguous streak:

```sql
WITH distinct_logins AS (
    -- Step 1: Deduplicate multiple logins on the same day
    SELECT DISTINCT user_id, login_date::DATE AS login_day
    FROM user_logins
),
numbered_logins AS (
    -- Step 2: Consecutive days yield a constant (login_day - row_number * 1 day)
    SELECT
        user_id,
        login_day,
        login_day - (ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_day) * INTERVAL '1 day') AS streak_group
    FROM distinct_logins
)
SELECT
    user_id,
    MIN(login_day) AS streak_start,
    MAX(login_day) AS streak_end,
    COUNT(*) AS streak_length_days
FROM numbered_logins
GROUP BY user_id, streak_group
ORDER BY user_id, streak_start;
```

![window_gaps_and_islands.svg](./attachments/window_gaps_and_islands.svg)

---

### 6. Performance Traps, Optimization & Quick Reference

- **`ROWS` vs. Default `RANGE` Speedup (2×–10× Faster)**:
  - Default `RANGE` inspects peer ties on `ORDER BY` at every row, whereas explicit `ROWS` advances a physical row pointer directly.
  - Always specify `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` for running aggregates when physical row order suffices:

```sql
-- SLOW (Default RANGE mode — peer-tie checks on every row):
SUM(amount) OVER (ORDER BY created_at)

-- FAST (Explicit ROWS mode — direct physical pointer advance):
SUM(amount) OVER (ORDER BY created_at ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
```

- **Eliminating the `Sort` Node via Composite B-Tree Indexes**:
  - Window queries frequently spend 80%+ of runtime inside `Sort`. Creating a composite B-Tree index matching `(PARTITION BY, ORDER BY)` in exact order lets PostgreSQL stream pre-ordered tuples via an `Index Scan` or `Index-Only Scan` in `O(N)` time with zero sort buffers (see [indexing.md](./indexing.md)):

```sql
-- Target window: WINDOW w AS (PARTITION BY customer_id ORDER BY order_date DESC)
CREATE INDEX idx_orders_cust_date
ON customer_orders (customer_id, order_date DESC);
```

- **Preventing Disk Spills (`work_mem`)**:
  - Inspect `EXPLAIN (ANALYZE, BUFFERS)` for `Sort Method: external merge  Disk: 45200kB` (see [explain_analyze.md](./explain_analyze.md)).
  - Temporarily raise `work_mem` for heavy analytical sessions/transactions:

```sql
SET work_mem = '256MB';
-- Execute window query
RESET work_mem;
```

- **Summary Reference Template**:

```sql
SELECT
    col1, col2,
    -- 1. Numbering:
    ROW_NUMBER() OVER w,
    -- 2. Value navigation:
    LAG(col2, 1) OVER w,
    LEAD(col2, 1) OVER w,
    -- 3. Cumulative Running Aggregate:
    SUM(col2) OVER (
        w ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ),
    -- 4. Moving Average (3-row frame):
    AVG(col2) OVER (
        w ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    )
FROM table_name
WINDOW w AS (PARTITION BY col1 ORDER BY col2);
```
