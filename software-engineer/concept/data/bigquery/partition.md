# BigQuery Table Partitioning, Partition Pruning & Cost Economics

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 12, 2026               |
| Last Updated  | Dec 14, 2026               |

## References

- [BigQuery Official Documentation: Introduction to Partitioned Tables](https://cloud.google.com/bigquery/docs/partitioned-tables): Time-unit, ingestion-time, integer-range partitioning, and system fallback partitions
- [BigQuery Official Documentation: Querying Partitioned Tables](https://cloud.google.com/bigquery/docs/querying-partitioned-tables): Static and dynamic partition pruning, predicate pitfalls, and `require_partition_filter`
- [BigQuery Official Documentation: Introduction to Clustered Tables](https://cloud.google.com/bigquery/docs/clustered-tables): Block-level Zone Map sorting, automatic background re-clustering, and combining with partitioning
- [BigQuery Official Documentation: Quotas & Limits (Partitioned Tables)](https://cloud.google.com/bigquery/quotas#partitioned_tables): 10,000-partition cap, 4,000 partitions modified per job, and 5,000 partition modifications/day
- [BigQuery Official Documentation: `INFORMATION_SCHEMA.PARTITIONS`](https://cloud.google.com/bigquery/docs/information-schema-partitions): Inspecting per-partition row counts, logical bytes, and data skew
- [introduction.md](./introduction.md): BigQuery architecture (Colossus, Jupiter, Dremel), cost model, GoogleSQL, and backend patterns
- [row_oriented_heap.md](../postgres/row_oriented_heap.md): Contrast with PostgreSQL 8 KB row-oriented heap storage
- [indexing.md](../postgres/indexing.md): Contrast with PostgreSQL B-Tree and BRIN physical indexes

## Description

**Table partitioning** physically splits a BigQuery table into independent storage segments on Colossus so **partition pruning** can skip unreferenced segments at query-planning time. In BigQuery's On-Demand model—where queries are billed per byte read from storage and B-Tree indexes do not exist—partitioning is the primary mechanism for preventing **runaway queries** (queries that scan far more data than expected, causing high bills and slow execution).

## Concepts

### 1. On-Demand Cost Economics & The Three OLTP Misconceptions

Unlike PostgreSQL or MySQL—where an unindexed full scan spikes local CPU without changing your server bill—BigQuery On-Demand charges strictly for raw bytes read from Colossus for the columns referenced in your SQL.

- **On-Demand Rate**: **\$6.25 per TiB** ($2^{40}$ bytes) scanned (first **1 TiB/month** is free per billing account).
- **Runaway Math (40 TiB Unpartitioned Table)**:
  - Single full scan: $40 \text{ TiB} \times \$6.25/\text{TiB} = \mathbf{\$250.00}$ per execution.
  - Automated cron every 10 minutes (6 runs/hour): $\$250 \times 6 = \mathbf{\$1,500/\text{hour}} \rightarrow \mathbf{\$36,000}$ in 24 hours.

| Relational (OLTP) Assumption                  | BigQuery Reality                                                                                                                               |
| :-------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| **`SELECT *` is fine with a `WHERE` filter**  | **Capacitor** stores each column in separate compressed files; `SELECT *` opens all 50+ column files instead of only the 2 columns you need.   |
| **`WHERE` uses an index to read a few pages** | **No B-Tree indexes exist.** Without partitioning, dates are interleaved across all blocks, forcing a full 40 TiB scan to evaluate `WHERE`.    |
| **`LIMIT 10` stops scanning after 10 rows**   | `LIMIT` runs at the **Dremel Root Coordinator** _after_ Leaf Slots pull all 40 TiB from Colossus (`SELECT * FROM raw_logs LIMIT 10` = \$250!). |

> [!IMPORTANT]
> **The Billing Boundary**: BigQuery meters bytes at the **Colossus-to-Dremel boundary** (as blocks stream over the 1+ Petabit/s Jupiter network into worker RAM). Once a byte leaves Colossus, you are billed for it—even if downstream `WHERE` predicates or `LIMIT` discard it in memory.

![bigquery_full_scan_vs_pruning.svg](./attachments/bigquery_full_scan_vs_pruning.svg)

---

### 2. Partitioning Internals: Strategies, Limits & Special Partitions

Partitioning segregates rows into distinct Colossus storage directories and tracks key-to-file mappings in BigQuery's global metadata catalog. For a 40 TiB table spanning 1 year (~110 GiB/day), daily partitioning lets a 1-day query prune 364 of 365 partitions—cutting scanned data from 40 TiB (**\$250.00**) to ~110 GiB (**\$0.67**, a **99.7% reduction**).

| Strategy             | Column Data Types               | Granularities                                     | Typical Use Case                                                               |
| :------------------- | :------------------------------ | :------------------------------------------------ | :----------------------------------------------------------------------------- |
| **Time-Unit Column** | `DATE`, `DATETIME`, `TIMESTAMP` | `HOUR`, `DAY`, `MONTH`, `YEAR`                    | Event logs, transactional order dates, user activity timestamps (best default) |
| **Ingestion Time**   | Pseudo-column `_PARTITIONTIME`  | `HOUR`, `DAY`, `MONTH`, `YEAR`                    | Raw streams lacking a reliable business timestamp in the schema                |
| **Integer Range**    | `INT64`                         | Configurable `RANGE_BUCKET(start, end, interval)` | Numeric sharding by `tenant_id`, `customer_id`, or `batch_id`                  |

- **Quotas & Granularity Math**:
  - **10,000 active partitions max per table** (excluding system fallback partitions):
    - `DAY`: $10{,}000 \text{ days} \approx 27.4 \text{ years}$.
    - `HOUR`: $10{,}000 \text{ hours} \approx 416 \text{ days}$ — avoid hourly partitioning for tables retained longer than 1 year.
    - `MONTH`: $10{,}000 \text{ months} \approx 833 \text{ years}$.
  - **Modification Caps**: Max **4,000 partitions modified per single job** (load, query, or DML) and **5,000 partition modifications per day** per table (streaming inserts via Storage Write API do not count toward the daily cap).
- **Special System Partitions** _(not prunable by normal date ranges)_:
  - `__NULL__`: Captures rows where the partition column is `NULL`.
  - `__UNPARTITIONED__`: Captures timestamps earlier than `1960-01-01` or later than `2159-12-31`, integers outside `RANGE_BUCKET`, and temporarily buffered streaming rows before background extraction.

```sql
-- 1. Time-Unit Column Partitioning (Recommended)
CREATE TABLE `my_project.analytics.user_events` (
    event_id STRING NOT NULL,
    user_id INT64 NOT NULL,
    event_type STRING,
    payload JSON,
    created_at TIMESTAMP NOT NULL
)
PARTITION BY DATE(created_at);

-- 2. Ingestion-Time Partitioning (_PARTITIONTIME / _PARTITIONDATE)
CREATE TABLE `my_project.analytics.raw_stream` (
    raw_payload STRING
)
PARTITION BY DATE(_PARTITIONTIME);

SELECT raw_payload
FROM `my_project.analytics.raw_stream`
WHERE _PARTITIONDATE = '2026-03-01';

-- 3. Integer Range Partitioning (0 to 1,000,000 in 10,000-ID buckets)
CREATE TABLE `my_project.analytics.customer_transactions` (
    transaction_id STRING,
    customer_id INT64,
    amount NUMERIC
)
PARTITION BY RANGE_BUCKET(
    customer_id,
    GENERATE_ARRAY(0, 1000000, 10000)
);
```

---

### 3. Partition Pruning Mechanics & Query Pitfalls

Before dispatching work to Leaf Slots, the query planner evaluates `WHERE` filters against catalog metadata and eliminates non-matching partitions from the read plan.

- **Static Partition Pruning (Compile Time)**: Triggered by constant literal predicates; exact bytes scanned are known before execution and accurately reported by `dryRun`.
- **Dynamic Partition Pruning (Runtime)**: Triggered when the filter depends on a subquery or join result; BigQuery evaluates the inner query first and skips non-matching outer partitions during execution.
- **Pitfall 1 — Wrapping the Partition Column in Expressions**: Applying arithmetic or non-prunable functions directly to the partition column prevents catalog lookup; always keep the partition column isolated on one side of the comparison.
- **Pitfall 2 — Timezone Mismatches**: `PARTITION BY DATE(created_at)` buckets partitions in **UTC**. Filtering with a non-UTC timezone (e.g., `DATE(created_at, 'America/New_York')`) forces BigQuery to scan adjacent UTC boundary partitions.

```sql
-- Static Pruning (exact cost known in dryRun)
SELECT user_id, event_type
FROM `my_project.analytics.user_events`
WHERE created_at >= TIMESTAMP '2026-03-01 00:00:00'
  AND created_at <  TIMESTAMP '2026-03-08 00:00:00';

-- Dynamic Pruning (resolved after scalar subquery finishes)
SELECT t.user_id, t.amount
FROM `my_project.analytics.transactions` t
WHERE DATE(t.created_at) = (
    SELECT MAX(DATE(report_date))
    FROM `my_project.analytics.batch_reports`
);

-- Pitfall 1: BAD (wraps column -> disables pruning) vs. GOOD (isolates column)
-- BAD:  WHERE TIMESTAMP_ADD(created_at, INTERVAL 2 DAY) = TIMESTAMP '2026-03-03 00:00:00'
SELECT COUNT(1)
FROM `my_project.analytics.user_events`
WHERE created_at = TIMESTAMP_SUB(TIMESTAMP '2026-03-03 00:00:00', INTERVAL 2 DAY);

-- Pitfall 2: RISKY (non-UTC civil date reads adjacent UTC partitions) vs. GOOD (UTC match)
-- RISKY: WHERE DATE(created_at, 'America/New_York') = '2026-03-01'
SELECT user_id, event_type
FROM `my_project.analytics.user_events`
WHERE DATE(created_at) = '2026-03-01';
```

#### Interaction

```mermaid
flowchart LR
    Q["SQL Query + WHERE Predicate"] --> P["Dremel Query Planner"]
    P --> C{"Evaluate Filter Against Partition Catalog"}
    C -->|"Constant Literal"| S["Static Pruning (Exact dryRun Bytes)"]
    C -->|"Subquery / Join Value"| D["Dynamic Pruning (Evaluated at Runtime)"]
    C -->|"Wrapped Column / Missing Filter"| F["Pruning Disabled (Full Table Scan)"]
    S & D --> L["Dispatch Only Matching Partition Files to Leaf Slots"]
```

---

### 4. Partitioning vs. Clustering (Two-Level Storage Hierarchy)

Partitioning divides a table into **coarse physical segments** (e.g., by day), while **Clustering** sorts rows inside each partition into contiguous Capacitor blocks with **Min/Max Zone Maps** for fine-grained block skipping.

![bigquery_partition_and_cluster_hierarchy.svg](./attachments/bigquery_partition_and_cluster_hierarchy.svg)

| Attribute           | Partitioning                                  | Clustering                                                       |
| :------------------ | :-------------------------------------------- | :--------------------------------------------------------------- |
| **Granularity**     | Coarse segments (`HOUR`, `DAY`, `MONTH`, Int) | Fine-grained Capacitor file blocks                               |
| **Pruning Engine**  | Global catalog directory metadata             | **Zone Maps** (min/max values stored in Capacitor block headers) |
| **Column Limit**    | Exactly **1 column**                          | Up to **4 columns** (column order determines filter efficiency)  |
| **Cost Estimation** | Exact bytes known upfront in `dryRun`         | Exact savings determined dynamically during execution            |
| **Cardinality**     | Low to medium (< 10,000 active values)        | High to low (`tenant_id`, `user_id`, `uuid`, `status`)           |
| **Maintenance**     | Automatic partition creation on write         | Automatic background re-clustering by Google slots (\$0 cost)    |

---

### 5. Production Cost Guardrails & Lifecycle Automation

Combine schema-level enforcement, SDK hard caps, CI pre-flight checks, and partition expiration to prevent accidental multi-hundred-dollar bills.

- **Schema Guardrail (`require_partition_filter = true`)**: Rejects any query omitting a partition predicate at plan time with `Cannot query over table without a filter that is evaluated when the query is planned...`.
- **Automatic Partition Expiration (`partition_expiration_days`)**: Drops stale partitions automatically to cap storage spend without running DML `DELETE` jobs.

```sql
-- Enforce mandatory partition filtering (CREATE or ALTER)
CREATE TABLE `my_project.analytics.user_events` (
    event_id STRING,
    created_at TIMESTAMP
)
PARTITION BY DATE(created_at)
OPTIONS (
    require_partition_filter = true
);

ALTER TABLE `my_project.analytics.user_events`
SET OPTIONS (
    require_partition_filter = true,
    partition_expiration_days = 90
);
```

- **SDK Circuit Breaker (`maximum_bytes_billed`) & Pre-Flight Validation (`dryRun`)**:

```python
from google.cloud import bigquery

client = bigquery.Client()
sql = """
    SELECT user_id, COUNT(1) AS event_count
    FROM `my_project.analytics.user_events`
    WHERE DATE(created_at) BETWEEN '2026-03-01' AND '2026-03-07'
    GROUP BY user_id
"""

# 1. Pre-flight dry run ($0) in backend or CI/CD
dry_cfg = bigquery.QueryJobConfig(dry_run=True, use_query_cache=False)
dry_job = client.query(sql, job_config=dry_cfg)
bytes_scanned = dry_job.total_bytes_processed
cost_usd = (bytes_scanned / (1024**4)) * 6.25
print(f"Pre-flight: {bytes_scanned / (1024**3):.2f} GiB | Est. Cost: ${cost_usd:.4f}")

# 2. Hard budget ceiling: abort with 0 bytes billed if > 50 GiB (~$0.31)
safe_cfg = bigquery.QueryJobConfig(
    maximum_bytes_billed=50 * 1024 * 1024 * 1024
)
try:
    results = client.query(sql, job_config=safe_cfg).result()
except Exception as err:
    # Triggers: Query exceeded limit for bytes billed
    print(f"Query aborted to protect budget: {err}")
```

---

### 6. Monitoring Partitions & Production Checklist

Use `INFORMATION_SCHEMA.PARTITIONS` to track per-partition row counts, storage growth, and skew (e.g., unexpectedly large `__NULL__` or `__UNPARTITIONED__` partitions).

```sql
SELECT
    partition_id,
    total_rows,
    ROUND(total_logical_bytes / (1024 * 1024 * 1024), 2) AS size_gib,
    last_modified_time
FROM `my_project.analytics.INFORMATION_SCHEMA.PARTITIONS`
WHERE table_name = 'user_events'
ORDER BY partition_id DESC
LIMIT 30;
```

- **Production Checklist**:
  - Never leave tables over **10 GB** unpartitioned when they have a date, timestamp, or integer filter dimension.
  - Always enable `require_partition_filter = true` on high-volume production tables.
  - Always configure `maximum_bytes_billed` in backend SDK clients to block runaway queries at \$0.
  - Pair **time-based Partitioning** (coarse pruning) with **high-cardinality Clustering** (`tenant_id`, `user_id`, `status`).
  - Never rely on `LIMIT` to control On-Demand scan costs.
