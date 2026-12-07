# LogQL: Grafana Loki Query Language Reference & Performance Guide

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [LogQL Log Queries Documentation](https://grafana.com/docs/loki/latest/query/log_queries/): Stream selectors, line filters, parsers, label filters, formatters, and drop/keep stages
- [LogQL Metric Queries Documentation](https://grafana.com/docs/loki/latest/query/metric_queries/): Log range aggregations, unwrapped range aggregations, vector aggregations, and `offset`
- [LogQL Reference](https://grafana.com/docs/loki/latest/query/query_reference/): Binary operators, vector matching (`on`/`ignoring`/`group_left`), pattern match filters, and pipeline errors
- [LogQL Query Best Practices](https://grafana.com/docs/loki/latest/query/bp-query/): Filter ordering, parser cost trade-offs, and high-throughput query optimization
- [LogQL Template Functions](https://grafana.com/docs/loki/latest/query/template_functions/): Go `text/template` functions available in `line_format` and `label_format`
- [LogQL IP Matching](https://grafana.com/docs/loki/latest/query/ip/): CIDR, IPv4/IPv6 range, and single-IP matching via `ip()`
- [loki.md](./loki.md): Companion architecture guide covering Loki streams, TSDB v13, structured metadata, and query execution
- [observability.md](./observability.md): Correlating Prometheus metrics, Tempo traces, and Loki logs via `trace_id`

## Description

**LogQL** is Grafana Loki's Prometheus-inspired query language for filtering, parsing, formatting, and aggregating log streams at query time (**schema-on-read**). It unifies two complementary query modes in one syntax: **Log Queries** (distributed grep and structured field extraction returning log lines) and **Metric Queries** (range and vector aggregations converting log streams into numeric time series for dashboards and alerts).

## Concepts

### 1. Query Anatomy & Left-to-Right Pipeline Execution

Every LogQL query starts with a mandatory **Log Stream Selector** and chains optional **Log Pipeline** stages left-to-right, short-circuiting immediately whenever a line is filtered out.

- **Two Query Types**:
  - **Log Queries**: Stream selector + optional pipeline stages; return matching log lines and their labels.
  - **Metric Queries**: Wrap a log query (plus a `[duration]` window) inside a range aggregation (e.g., `rate(...)`, `sum_over_time(...)`) and optional PromQL-style vector aggregations and binary operators; return numeric time series.
- **Quoting & Comments**:
  - **Double Quotes (`"..."`)**: Standard string literal requiring backslash escaping (e.g., `"\\w+"`).
  - **Backticks (`` `...` ``)**: Raw string literal requiring **no** escaping—ideal for RE2 regexes, JSON fragments, and `line_format` templates (e.g., `` `\w+` `` equals `"\\w+"`).
  - **Comments**: Line comments start with `#`.

#### Interaction

```mermaid
flowchart LR
    S["1. Stream Selector<br/>(TSDB Index Lookup)"] --> LF["2. Line Filters<br/>(|=, !=, |~, !~, |>, !>)"]
    LF --> P["3. Parsers<br/>(| pattern, | logfmt, | json, | regexp)"]
    P --> LabF["4. Label Filters<br/>(| status >= 500, | trace_id=...)"]
    LabF --> Fmt["5. Format & Label Ops<br/>(line_format, label_format, drop, keep)"]
    Fmt -->|"Log Query"| OutLog["Filtered Log Lines"]
    Fmt -->|"Metric Query"| Unwrap["6. Optional | unwrap field<br/>+ Range Agg [5m]"]
    Unwrap --> Vec["7. Vector Agg & Binary Ops<br/>(sum by, topk, /)"]
    Vec --> OutMet["Numeric Time Series"]
```

```logql
# Full LogQL anatomy: selector -> line filter -> parser -> typed label filter
{namespace="checkout", service_name="order-api"}
  |= "POST /orders"
  != "healthcheck"
  | json
  | status >= 500 and duration > 250ms
  | line_format "{{.method}} {{.path}} status={{.status}} latency={{.duration}}"
```

---

### 2. Log Stream Selectors & Label Matchers

The **Log Stream Selector** (`{...}`) is required in every query and is the only stage evaluated against the **TSDB index** before chunks are downloaded from object storage.

- **Syntax**: Comma-separated `label<op>"value"` matchers joined with logical `AND`. At least one non-empty matcher is required to prevent unbounded full-cluster scans.
- **Supported Operators**:

| Operator | Meaning                    | Example                                    |
| :------- | :------------------------- | :----------------------------------------- |
| `=`      | Exact equality             | `{env="prod", service_name="payment-api"}` |
| `!=`     | Not equal                  | `{env="prod", level!="debug"}`             |
| `=~`     | Regex matches (RE2)        | `{service_name=~"order-api\|payment-api"}` |
| `!~`     | Regex does not match (RE2) | `{pod!~`canary-\d+`}`                      |

- **Anchoring & Newline Gotcha**:
  - Unlike line filter regexes, label matchers `=~` and `!~` are **fully anchored** (`^...$`) against the entire label value. `{app=~"api"}` only matches `app="api"`, not `app="order-api"` (use `{app=~".*api.*"}`).
  - `.` in label matchers does **not** match newline characters by default; prefix with `(?s)` or use `[\S\s]` if a label value can span lines.

```logql
# Exact multi-label selector (fastest index lookup)
{cluster="us-east-1", namespace="checkout", service_name="order-api"}

# Regex alternation with negative exclusion
{namespace="checkout", service_name=~"order-.*|cart-.*", env!="dev"}

# Match label values that may contain newlines using RE2 single-line mode
{service_name=~"(?s).*checkout.*"}
```

---

### 3. Line Filter Expressions (Distributed Grep)

Line filters scan raw, decompressed log lines before any structured parsing runs—discarding non-matching lines at maximum speed.

- **Filter Operators**:

| Operator            | Semantics                               | Notes                                                                    |
| :------------------ | :-------------------------------------- | :----------------------------------------------------------------------- |
| `\|= "text"`        | Line contains substring                 | Fastest (`bytes.Contains`); case-sensitive                               |
| `!= "text"`         | Line does not contain substring         | Fast substring exclusion                                                 |
| `\|~ "regex"`       | Line matches RE2 regex                  | **Unanchored**; `.` matches newlines; prefix `(?i)` for case-insensitive |
| `!~ "regex"`        | Line does not match RE2 regex           | **Unanchored** negative regex                                            |
| `\|> "<_> pattern"` | Line matches pattern (Loki 3.0+)        | Fast structural match using `<_>` wildcards without regex backtracking   |
| `!> "<_> pattern"`  | Line does not match pattern (Loki 3.0+) | Fast structural exclusion of noisy log templates                         |

- **Chaining & Short-Circuiting**: Multiple line filters chain with implicit `AND` and execute left-to-right. Place the most selective `|=` or `!=` filter first so downstream regexes and parsers run on only a tiny fraction of lines.
- **IP Address Matching (`ip()`)**: Both line filters and label filters support exact IPv4/IPv6 addresses, CIDR blocks (`10.0.0.0/8`), and inclusive IP ranges (`192.168.1.1-192.168.1.50`).
- **ANSI Stripping (`| decolorize`)**: Strips terminal ANSI escape/color sequences before downstream filtering or display.

```logql
# Substring chain: keep errors, drop timeouts, avoid JSON quote escaping via backticks
{service_name="order-api"} |= "error" != "context canceled" |= `"status":5`

# Case-insensitive RE2 regex line filter
{service_name="order-api"} |~ `(?i)deadlock|connection refused`

# Loki 3.0+ pattern match filter (faster than regex for structured log templates)
{service_name="nginx"} |> `<_> "POST /api/v1/orders <_>" 5<_>` !> `<_> "GET /healthz <_>"`

# IP CIDR and range matching inside raw log lines
{service_name="edge-proxy"} |= ip("192.168.4.0/24") != ip("192.168.4.10-192.168.4.20")

# Strip ANSI color codes emitted by CLI / dev loggers
{service_name="worker"} | decolorize |= "ERROR"
```

---

### 4. Parsers & Structured Metadata Extraction

Parsers turn unindexed log payloads into temporary query-time labels so you can filter, format, and aggregate on dynamic fields without indexing them at write time.

- **Shared Parser Semantics**:
  - **Key Sanitization**: Extracted keys are automatically sanitized to Prometheus label rules (ASCII letters, digits, `_`, `:`; cannot start with a digit). For example, `{"a.b": {"c": "d"}}` becomes `a_b_c="d"`.
  - **Collision Handling**: If an extracted label shares a name with an existing stream label, Loki suffixes the extracted one with `_extracted` (e.g., `level_extracted`). If the same key appears twice in one line, **only the first value is kept**.
  - **Non-Destructive Errors**: Malformed lines are **not** dropped by a parser; instead Loki attaches the system label `__error__` (e.g., `JSONParserErr`, `LogfmtParserErr`) and passes the line downstream.
- **Parser Cost Ranking (Fastest → Slowest)**:

| Parser                                | Relative Speed | Best For                                        | Key Behavior                                                                                                  |
| :------------------------------------ | :------------- | :---------------------------------------------- | :------------------------------------------------------------------------------------------------------------ |
| **Structured Metadata** _(no parser)_ | Fastest        | Loki 3.0+ native fields (`trace_id`, `user_id`) | Stored alongside chunk lines; filter directly (`\| trace_id="..."`) with zero body parsing; Bloom-accelerated |
| `\| pattern "..."`                    | Very fast      | Fixed-layout text logs (Nginx, Envoy, syslog)   | Explicit `<field>` and `<_>` skip captures; anchored at line start unless prefixed with `<_>`                 |
| `\| logfmt`                           | Fast           | Go / Rust `key=value` structured logs           | Supports selective extraction, `--strict`, and `--keep-empty` flags                                           |
| `\| json`                             | Moderate       | Structured JSON logs                            | Flattens nested objects with `_` (skips arrays); selective path expressions extract arrays and cut CPU cost   |
| `\| unpack`                           | Moderate       | JSON-packed logs from shippers (e.g., `_entry`) | Extracts embedded labels and replaces the log line with `_entry`                                              |
| `\| regexp "..."`                     | Slowest        | Irregular/unstructured text                     | Go RE2 with named capture groups `(?P<name>...)`                                                              |

```logql
# 1. Structured Metadata (Loki 3.0+): zero parsing needed—filter directly after selector
{cluster="prod", service_name="order-api"} | trace_id="4bf92f3577b34da6a3ce929d0e0e4736"

# 2. JSON parser: full flatten (skips arrays) vs selective extraction (faster + supports arrays)
{service_name="order-api"} |= "500" | json
{service_name="order-api"} |= "500" | json status="response.status", ua=`request.headers["User-Agent"]`, first_host="servers[0]"

# 3. logfmt parser: full, selective rename, and strict/keep-empty flags (flags come before fields)
{service_name="auth"} | logfmt
{service_name="auth"} | logfmt --strict --keep-empty level, client_ip="fwd", duration

# 4. Pattern parser: anchored at start; use <_> to skip prefix or unwanted tokens
{service_name="nginx"}
  | pattern `<ip> - - <_> "<method> <uri> <_>" <status> <bytes> <_> "<user_agent>" <_>`

# Unanchored pattern (starts with <_> to skip leading tokens)
{service_name="loki"} | pattern `<_> msg="<method> <path> (<status>) <latency>"`

# 5. Regexp parser: requires at least one named RE2 capture group (?P<name>...)
{service_name="legacy-app"}
  | regexp `(?P<method>\w+) (?P<path>[\w/]+) \((?P<status>\d+)\) (?P<duration>[\d.]+m?s)`

# 6. Unpack + chained parser: unpack embedded JSON wrapper, then parse inner logfmt _entry
{service_name="packed-app"} | unpack | logfmt | level="error"
```

> [!TIP]
> **Use Selective `| json` / `| logfmt` Extraction on Wide Payloads**: Calling bare `| json` parses and allocates every nested key on every line. Specifying only the fields you need (`| json status="response.status", latency="duration_ms"`) reduces CPU and memory allocation significantly and lets you access array elements (`items[0]`).

---

### 5. Label Filter Expressions & Pipeline Error Handling

Label filters evaluate typed predicates against **stream labels**, **structured metadata**, and **parser-extracted labels** anywhere in the pipeline.

- **Automatic Type Inference (from Right-Hand Literal)**:

| Inferred Type        | Supported Operators                     | Literal Examples & Notes                                                                              |
| :------------------- | :-------------------------------------- | :---------------------------------------------------------------------------------------------------- |
| **String**           | `=`, `!=`, `=~`, `!~`                   | `"error"`, `` `5..` ``; **only type that can filter `__error__`**; regexes are fully anchored         |
| **Number** (float64) | `==` or `=`, `!=`, `>`, `>=`, `<`, `<=` | `500`, `0.95`                                                                                         |
| **Duration**         | `==` or `=`, `!=`, `>`, `>=`, `<`, `<=` | `300ms`, `1.5s`, `2h45m` (units: `ns`, `us`/`µs`, `ms`, `s`, `m`, `h`; label value must carry a unit) |
| **Bytes**            | `==` or `=`, `!=`, `>`, `>=`, `<`, `<=` | `20B`, `512KiB`, `42MB`, `1.5GiB` (decimal `kB`/`KB`/`MB`/`GB`/`TB` & binary `KiB`/`MiB`/`GiB`/`TiB`) |
| **IP**               | `=`, `!=` with `ip(...)`                | `client_ip = ip("10.0.0.0/8")`                                                                        |

- **Boolean Chaining & Precedence**:
  - Combine predicates with `and` / `or`; a comma (`,`), whitespace, or new pipe (`|`) is equivalent to `and`.
  - Evaluation precedence is **strictly left-to-right** (unlike SQL/C where `and` binds tighter than `or`). Always use parentheses `(...)` when mixing `and` and `or`.
- **Handling `__error__` Pipeline Errors**:
  - Parse failures or failed numeric/duration/byte conversions attach `__error__` instead of dropping lines.
  - Filter out malformed lines with `| __error__=""` (or isolate broken logs for debugging with `| __error__!=""`).
  - Place `| __error__=""` **after** the stage that can produce errors (including after `| unwrap ...`).

```logql
# Typed comparisons with explicit parentheses (left-to-right precedence!)
{service_name="order-api"}
  | json
  | (status >= 500 or duration > 500ms) and response_bytes > 10KiB
  | client_ip != ip("10.0.0.0/8")

# Drop unparseable lines cleanly
{service_name="order-api"} | json | __error__="" | level="error"

# Debug malformed log lines that failed JSON parsing
{service_name="order-api"} | json | __error__!=""
```

> [!IMPORTANT]
> **Metric Queries Reject `__error__`**: Log queries pass lines tagged with `__error__` to Grafana, but **metric queries abort with an HTTP error** if any line carries `__error__`. Always append `| __error__=""` after parsers or `| unwrap` inside metric queries and alerting rules.

---

### 6. Formatting & Label Manipulation Stages

Formatting and label-shaping stages rewrite log lines for human readability, normalize label names/units, and strip unnecessary high-cardinality labels before aggregation.

- **`| line_format "<template>"`**: Rewrites the displayed log line using Go `text/template`. Access labels via `{{.label}}`, the raw line via `{{__line__}}`, timestamp via `{{__timestamp__}}`, and built-in math/string helpers (`div`, `add`, `sub`, `mul`, `upper`, `lower`, `trunc`, `regexReplaceAll`, `humanizeDuration`, `indent`).
- **`| label_format`**: Renames or derives labels in a comma-separated list:
  - **Rename (`dst=src`)**: Moves `src` to `dst` and **drops** `src`.
  - **Template (`dst="{{.src}}"`)**: Evaluates template into `dst` and **preserves** `src`. Useful for appending units (e.g., `duration="{{.latency_ms}}ms"`) so typed duration filters work on raw millisecond numbers.
  - A label name may only appear once per `label_format` stage; chain two `| label_format` stages to mutate twice.
- **`| drop` & `| keep`**:
  - `| drop a, b, c=~"tmp_.*"` removes matching labels (including `__error__`).
  - `| keep a, b, status="500"` keeps only matching labels and drops all others—**except** Loki's runtime `__error__` and `__error_details__` labels, which require `| drop __error__` or `| __error__=""`.

```logql
# Rewrite verbose JSON into a compact, scannable console line
{service_name="order-api"}
  | json
  | line_format "{{.level | upper}} {{.method}} {{.path}} ({{.status}}) {{div .duration_ms 1000}}s"

# Append "ms" unit via label_format so typed duration filtering works
{service_name="order-api"}
  | json
  | label_format latency="{{.duration_ms}}ms", svc=service_name
  | latency > 250ms

# Trim noisy extracted labels before displaying or aggregating
{service_name="order-api"}
  | json
  | keep service_name, method, status, duration_ms
  | drop __error__
```

---

### 7. Metric Queries: Log Range & Unwrapped Range Aggregations

Metric queries wrap a log query and a `[range]` duration (Prometheus syntax: `s`, `m`, `h`, `d`, `w`) in a range aggregation function to turn log volume or extracted numeric values into time series.

#### a. Log Range Aggregations (Line Count & Byte Volume)

| Function                      | Output                                      | Primary Use Case                                      |
| :---------------------------- | :------------------------------------------ | :---------------------------------------------------- |
| `rate(log-range)`             | Matching log lines per second               | Request/error throughput per stream                   |
| `count_over_time(log-range)`  | Total matching log lines in window          | Exact error counts over `[5m]` / `[1h]`               |
| `bytes_rate(log-range)`       | Raw log bytes per second                    | Detecting sudden log-volume / cost spikes             |
| `bytes_over_time(log-range)`  | Total raw log bytes in window               | Per-service ingestion accounting                      |
| `absent_over_time(log-range)` | `1` if zero logs in window, empty otherwise | Dead-man's-switch alerts when a service stops logging |

- **`offset` Modifier**: Shifts the evaluation window backward in time. Must appear **immediately after** the `[duration]` range selector (inside the function call), never outside.

```logql
# Error lines per second over 5m windows
rate({namespace="checkout", service_name="order-api"} |= "ERROR" [5m])

# Total log bytes ingested per service over the last 1h
sum by (service_name) (bytes_over_time({namespace="checkout"}[1h]))

# Compare current 5m error count against 24 hours ago (offset MUST follow [5m])
count_over_time({service_name="order-api"} |= "ERROR" [5m] offset 24h)

# Alert when heartbeat worker emits zero logs for 10 minutes
absent_over_time({service_name="billing-cron"}[10m])
```

#### b. Unwrapped Range Aggregations (Numeric Values Extracted from Logs)

Appending `| unwrap <label>` tells Loki to treat an extracted label's numeric value (instead of line count) as the sample value for range aggregation.

- **Conversion Functions**: Label values default to 64-bit floats; wrap with a converter for formatted strings:
  - `| unwrap duration_seconds(field)` (or shorthand `| unwrap duration(field)`): Parses Go durations (`250ms`, `1.5s`) into seconds.
  - `| unwrap bytes(field)`: Parses byte strings (`5MiB`, `32KB`) into raw bytes.
- **Error Filtering Rule**: Label filter expressions are the **only** stage allowed after `unwrap`—always add `| __error__=""` after `unwrap` to prevent conversion failures from failing the metric query.
- **Direct Grouping**: Unwrapped range aggregations (except `sum_over_time`, `absent_over_time`, `rate`, and `rate_counter`) accept a trailing `by (...)` or `without (...)` clause directly (e.g., `quantile_over_time(0.99, ... [5m]) by (route)`).
- **Unwrapped Range Functions**:

| Function                                 | Output                                                                             |
| :--------------------------------------- | :--------------------------------------------------------------------------------- |
| `rate(unwrapped-range)`                  | Per-second rate of the sum of all unwrapped values in window                       |
| `rate_counter(unwrapped-range)`          | Per-second rate treating unwrapped values as a monotonic counter (handles resets)  |
| `sum_over_time(unwrapped-range)`         | Sum of unwrapped values in window                                                  |
| `avg_over_time(unwrapped-range)`         | Arithmetic mean of unwrapped values                                                |
| `min_over_time` / `max_over_time`        | Minimum / maximum value in window                                                  |
| `first_over_time` / `last_over_time`     | Chronologically first / last value in window                                       |
| `stddev_over_time` / `stdvar_over_time`  | Population standard deviation / variance                                           |
| `quantile_over_time(φ, unwrapped-range)` | $\phi$-quantile ($0 \le \phi \le 1$, e.g., `0.95`, `0.99`) across values in window |

```logql
# p99 request latency (in seconds) per route over 5m using Go duration strings (e.g., "142ms")
quantile_over_time(0.99,
  {service_name="order-api"}
    | json route="http.route", latency="http.duration"
    | unwrap duration_seconds(latency)
    | __error__=""
  [5m]
) by (route)

# Total response payload bytes per service over 15m
sum by (service_name) (
  sum_over_time(
    {namespace="checkout"}
      | json response_size
      | unwrap bytes(response_size)
      | __error__=""
    [15m]
  )
)
```

---

### 8. Vector Aggregations, Binary Operators & Vector Matching

Once a range aggregation produces an instant vector of labeled time series, LogQL supports PromQL-compatible vector aggregations, arithmetic/comparison/set operators, and label matching.

- **Vector Aggregation Operators**:
  - `sum`, `avg`, `min`, `max`, `count`, `stddev`, `stdvar`: Aggregate across series, controlled by `by (label1, label2)` (keep only listed labels) or `without (label1)` (drop listed labels).
  - `topk(k, expr)` / `bottomk(k, expr)`: Return top/bottom $k$ series preserving original labels.
  - `approx_topk(k, expr)` _(Loki 3.3+)_: Probabilistic, lower-memory top-$k$ approximation for high-cardinality series (**instant queries only**; does not support `by`/`without` grouping).
  - `sort(expr)` / `sort_desc(expr)`: Sort vector ascending/descending by sample value (**instant queries only**; range query ordering is unspecified).
  - **Deduplication Pattern**: LogQL has no `distinct` or `dedup` keyword for log lines; use `sum by (field) (count_over_time(...[1h]))` to enumerate unique values of a field.
- **Binary Operators & Matching**:
  - **Arithmetic**: `+`, `-`, `*`, `/`, `%`, `^` (standard math precedence; left-associative within a level).
  - **Comparison**: `==`, `!=`, `>`, `>=`, `<`, `<=`. Filter non-matching series by default; append `bool` (`> bool 0.05`) to return `0`/`1` values instead of dropping series.
  - **Logical / Set (vector-to-vector only)**: `and` (intersection), `or` (union), `unless` (complement).
  - **Vector Matching Modifiers**: By default binary ops match series with identical label sets; use `on (label_list)` or `ignoring (label_list)`, plus `group_left (extra_labels)` / `group_right (extra_labels)` for many-to-one / one-to-many division (e.g., error share by `(service_name, status)` divided by total per `(service_name)`).
- **Utility Functions**:
  - `vector(0)`: Emits a labelless `0` series—chain with `or vector(0)` so empty error queries render `0` instead of `No data` in dashboards and alerts.
  - `label_replace(v, dst, replacement, src, regex)`: Rewrites or copies a metric vector label using RE2 capture groups (`$1`, `$2`).

```logql
# Many-to-one vector matching: percentage of requests by (service_name, status)
sum by (service_name, status) (
  rate({namespace="checkout"} | json status | __error__="" [5m])
)
/ on (service_name) group_left
sum by (service_name) (
  rate({namespace="checkout"} | json status | __error__="" [5m])
) * 100

# Zero-filled error rate for reliable alerting and dashboards
sum(rate({service_name="order-api"} |= "ERROR" [5m])) or vector(0)

# Top 10 most frequent error messages (instant query, Loki 3.3+)
approx_topk(10,
  sum by (err_code) (
    count_over_time({service_name="order-api"} |= "ERROR" | json err_code | __error__="" [1h])
  )
)
```

---

### 9. Performance Best Practices & Production Query Recipes

Because Loki scans unindexed chunks in parallel, query latency is governed by how many chunks are downloaded and how early lines are discarded in the pipeline.

- **Query Optimization Checklist**:
  1. **Narrow the Stream Selector First**: Specify exact equality labels (`cluster`, `namespace`, `service_name`) before falling back to regexes (`=~`).
  2. **Filter Before Parsing**: Place cheap substring/pattern filters (`|=`, `!=`, `|>`) _before_ `| json` or `| logfmt` so 95%–99% of lines are skipped before CPU-heavy parsing runs.
  3. **Pick the Cheapest Filter & Parser**: Prefer `|=` and `|>` over `|~`; prefer **Structured Metadata** > `pattern` > `logfmt` > selective `json` > bare `json` > `regexp`.
  4. **Bound Time Range & Cardinality**: Avoid grouping `sum by (user_id)` or `sum by (trace_id)` on metric queries (hits `max_query_series`); `| drop` unneeded extracted labels early.
  5. **Promote Heavy Dashboard Queries to Recording Rules**: Pre-compute recurring SLO/RED queries in the Loki Ruler and serve dashboards from Prometheus/Mimir (see [loki.md](./loki.md)).

#### a. Copy-Pasteable Production Recipes

```logql
# 1. HTTP 5xx Error Ratio (%) per Service
(
  sum by (service_name) (
    rate({namespace="checkout"} |= `"status":5` | json status | status >= 500 | __error__="" [5m])
  )
  /
  sum by (service_name) (
    rate({namespace="checkout"} | json status | __error__="" [5m])
  )
) * 100

# 2. Trace Correlation: Pull all logs across services for a single OpenTelemetry trace_id
# Uses Loki 3.0+ Structured Metadata (zero JSON parsing, Bloom-filter accelerated)
{cluster="prod"} | trace_id="4bf92f3577b34da6a3ce929d0e0e4736"

# 3. Slow Endpoints (> 500ms) with clean one-line summary
{namespace="checkout", service_name="order-api"}
  |= "http.request"
  | json method, route, status, duration_ms
  | duration_ms > 500
  | line_format "{{.method}} {{.route}} status={{.status}} latency={{.duration_ms}}ms trace={{.trace_id}}"

# 4. Top 5 Noisiest Services by Raw Log Bytes (MB/min)
topk(5,
  sum by (service_name) (
    bytes_rate({cluster="prod"}[5m])
  ) * 60 / 1048576
)

# 5. Extract & Count Unique Error Codes (LogQL deduplication idiom)
sort_desc(
  sum by (error_code) (
    count_over_time({service_name="payment-api"} |= "error_code" | json error_code | __error__="" [1h])
  )
)
```

#### b. Querying from the CLI with `logcli`

```shell
# Configure Loki endpoint and tenant header
export LOKI_ADDR="https://loki.example.com"
export LOKI_ORG_ID="prod-checkout"

# Run a bounded log query over the last 30 minutes
logcli query --since=30m --limit=100 \
  '{namespace="checkout", service_name="order-api"} |= "ERROR" | json | status >= 500'

# Live-tail matching logs in real time (like tail -f)
logcli query --tail '{namespace="checkout", service_name="order-api"} |= "ERROR"'

# Run a metric instant query from the terminal
logcli instant-query \
  'sum by (service_name) (rate({namespace="checkout"} |= "ERROR" [5m]))'
```
