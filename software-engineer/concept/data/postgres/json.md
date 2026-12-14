# PostgreSQL JSON & JSONB: Architecture, Querying & Indexing

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 13, 2026               |
| Last Updated  | Dec 14, 2026               |

## References

- [PostgreSQL Official Documentation: JSON Types](https://www.postgresql.org/docs/current/datatype-json.html): `json` vs. `jsonb` storage, containment semantics, and GIN indexing (`jsonb_ops` vs. `jsonb_path_ops`)
- [PostgreSQL Official Documentation: JSON Functions and Operators](https://www.postgresql.org/docs/current/functions-json.html): Extraction operators, containment/existence operators, constructors, aggregates, SQL/JSON path (`@?`, `@@`), and SQL:2016 functions
- [indexing.md](./indexing.md): GIN inverted index internals, `jsonb_ops` vs. `jsonb_path_ops`, and B-Tree expression indexes on `jsonb`
- [array.md](./array.md): Comparing native PostgreSQL arrays against `jsonb` arrays (1-based vs. 0-based indexing)
- [advance_query.md](./advance_query.md): `LATERAL` joins and CTEs used to unnest and re-aggregate `jsonb` payloads
- [explain_analyze.md](./explain_analyze.md): Verifying GIN / B-Tree expression index usage and diagnosing TOAST or heap recheck overhead
- [row_oriented_heap.md](./row_oriented_heap.md): 8 KB heap pages and TOAST out-of-line storage for oversized JSONB columns
- [mvcc.md](./mvcc.md): Full-row tuple copies on `UPDATE` and why frequent updates to large JSONB documents cause table bloat

## Description

PostgreSQL provides first-class semi-structured document storage via **`json`** (raw validated text) and **`jsonb`** (decomposed binary format). Choosing `jsonb` with the right extraction, unnesting, aggregation, JSONPath, and indexing patterns lets relational schemas handle variable or third-party payloads without sacrificing query speed.

## Concepts

### 1. Core Storage Architecture: `json` vs. `jsonb`

Both types accept valid RFC 7159 / RFC 8259 JSON strings, but their internal engines differ fundamentally in storage layout, ingestion cost, query speed, and indexability.

![json_vs_jsonb_storage.svg](./attachments/json_vs_jsonb_storage.svg)

| Feature                           | `json` (Textual)                            | `jsonb` (Decomposed Binary)                                                                  |
| :-------------------------------- | :------------------------------------------ | :------------------------------------------------------------------------------------------- |
| **Physical Storage**              | Raw text string (like `text` / `varchar`)   | Decomposed binary (`jsonb` header, element count, metadata/offset table, sorted keys/values) |
| **Ingestion (`INSERT`) Speed**    | Faster (validates JSON syntax only)         | Slightly slower (parses, deduplicates keys, sorts keys, encodes binary)                      |
| **Query / Extraction Speed**      | Slow (`O(N)` full re-parse on every access) | Fast (`O(log N)` binary search over pre-sorted keys without re-parsing)                      |
| **Whitespace Preservation**       | Yes (exact whitespace & indentation kept)   | No (strips insignificant whitespace)                                                         |
| **Duplicate Keys**                | Preserved                                   | Eliminated (**last** encountered value wins)                                                 |
| **Key Ordering**                  | Preserved exactly as written                | Re-ordered (by key length, then lexicographically)                                           |
| **Indexability**                  | B-Tree expression index only                | **GIN**, B-Tree (full-value & expression), Hash                                              |
| **Containment (`@>`) & JSONPath** | No                                          | Yes                                                                                          |
| **Primary Use Case**              | Raw audit logs, byte-for-byte format replay | Production application state, dynamic document queries                                       |

---

### 2. Selecting & Extracting Data (`->`, `->>`, `#>`, `#>>`)

PostgreSQL provides four navigation operators—differing by whether they return a **JSON/JSONB fragment** or **unquoted scalar `text`**:

#### Interaction

```mermaid
flowchart LR
    Root["JSON Document"] -->|"'->' Returns JSON/JSONB"| SubDoc["Sub-Document / Sub-Array"]
    Root -->|"'->>' Returns TEXT"| Scalar["Scalar Value (text)"]
    Root -->|"'#>' Returns JSON/JSONB"| DeepDoc["Deep Nested Path"]
    Root -->|"'#>>' Returns TEXT"| DeepScalar["Deep Scalar Value (text)"]
```

| Operator  | Left Operand     | Right Operand     | Return Type      | Description                                                        |
| :-------- | :--------------- | :---------------- | :--------------- | :----------------------------------------------------------------- |
| **`->`**  | `json` / `jsonb` | `text` (key)      | `json` / `jsonb` | Extract JSON object field by key (JSON quotes preserved).          |
| **`->`**  | `json` / `jsonb` | `integer` (index) | `json` / `jsonb` | Extract JSON array element by 0-based index (negative = from end). |
| **`->>`** | `json` / `jsonb` | `text` (key)      | `text`           | Extract JSON object field as **unquoted scalar `text`**.           |
| **`->>`** | `json` / `jsonb` | `integer` (index) | `text`           | Extract JSON array element as **unquoted scalar `text`**.          |
| **`#>`**  | `json` / `jsonb` | `text[]` (path)   | `json` / `jsonb` | Extract nested object/array along path as JSON.                    |
| **`#>>`** | `json` / `jsonb` | `text[]` (path)   | `text`           | Extract nested object/array along path as **scalar `text`**.       |

#### a. `->` vs. `->>` & JSON `null` vs. SQL `NULL` Pitfalls

- **`->` keeps JSON typing and quotes**: Extracting `"admin"` with `->` returns `'"admin"'::jsonb`, not `'admin'::text`.
  - Writing `payload->'role' = 'admin'` raises `ERROR: invalid input syntax for type json` because PostgreSQL tries to parse `'admin'` as `jsonb`.
  - Casting `(payload->'role')::text = 'admin'` silently returns **`FALSE`** because serializing `jsonb` to `text` preserves the double quotes (`'"admin"' != 'admin'`).
  - Use `->>` / `#>>` when comparing against SQL `text` literals (or compare `jsonb` against `'"admin"'::jsonb`).
- **JSON `null` vs. Missing Key**: Given `payload = '{"a": null}'::jsonb`, `->` / `#>` distinguishes an explicit JSON `null` from a missing key, whereas `->>` / `#>>` collapses both to SQL `NULL`:

| Expression                    | Return Value    | `IS NULL` | `= 'null'::jsonb` |
| :---------------------------- | :-------------- | :-------- | :---------------- |
| `payload -> 'a'` (JSON null)  | `'null'::jsonb` | `FALSE`   | `TRUE`            |
| `payload ->> 'a'` (JSON null) | SQL `NULL`      | `TRUE`    | N/A (`text`)      |
| `payload -> 'missing'`        | SQL `NULL`      | `TRUE`    | `NULL` (falsy)    |
| `payload ->> 'missing'`       | SQL `NULL`      | `TRUE`    | N/A (`text`)      |

```sql
-- GIVEN: payload = '{"role": "admin", "age": 30, "a": null}'::jsonb

-- PITFALL 1: jsonb = 'admin' tries to parse 'admin' as jsonb -> syntax error!
-- SELECT payload->'role' = 'admin';          -- ERROR: invalid input syntax for type json

-- PITFALL 2: Casting -> with ::text keeps JSON double quotes -> always FALSE!
SELECT (payload->'role')::text = 'admin';     -- FALSE ('"admin"' != 'admin')

-- CORRECT: Use ->> for scalar text comparison (or compare jsonb literals)
SELECT payload->>'role' = 'admin';            -- TRUE
SELECT payload->'role' = '"admin"'::jsonb;    -- TRUE

-- Distinguishing JSON null vs. missing key:
SELECT (payload -> 'a') IS NULL;              -- FALSE ('null'::jsonb)
SELECT (payload -> 'a') = 'null'::jsonb;      -- TRUE  (explicit JSON null)
SELECT (payload ->> 'a') IS NULL;             -- TRUE  (converted to SQL NULL)
SELECT (payload -> 'missing') IS NULL;        -- TRUE  (key does not exist)
```

#### b. Extraction, Array Indexing & Type Casting Examples

Sample schema used across examples below:

```sql
CREATE TABLE customer_orders (
    id SERIAL PRIMARY KEY,
    reference VARCHAR(50) NOT NULL,
    payload JSONB NOT NULL
);

INSERT INTO customer_orders (reference, payload) VALUES
(
    'ORD-2026-001',
    '{
        "customer": {
            "name": "Sarah Connor",
            "tier": "vip",
            "address": {
                "city": "Los Angeles",
                "zipcode": "90001"
            }
        },
        "items": [
            {"sku": "SKU-A1", "name": "Mechanical Keyboard", "qty": 1, "price": 120.00},
            {"sku": "SKU-B2", "name": "USB-C Cable", "qty": 2, "price": 15.50}
        ],
        "is_paid": true,
        "total": 151.00
    }'::jsonb
);
```

```sql
-- 1. Top-level, nested fields, and direct path extraction (#>>)
SELECT
    reference,
    payload->'customer' AS customer_json,
    payload->'customer'->>'name' AS customer_name,
    payload#>>'{customer,address,city}' AS city,
    payload#>>'{customer,address,zipcode}' AS zipcode
FROM customer_orders;

-- 2. Array elements by 0-based index (and negative index from end)
SELECT
    reference,
    payload->'items'->0->>'name' AS first_item_name,
    (payload->'items'->0->>'price')::numeric AS first_item_price,
    payload->'items'->-1->>'name' AS last_item_name
FROM customer_orders;

-- 3. Filtering & explicit type casting in WHERE (since ->> returns text)
SELECT reference, payload#>>'{customer,name}' AS customer_name
FROM customer_orders
WHERE (payload->>'is_paid')::boolean = true
  AND (payload->>'total')::numeric >= 100.00
  AND payload->'customer'->>'tier' = 'vip';
```

> [!TIP]
> **Performance: `#>>` vs. Chained `->` / `->>` on `jsonb`**:
> `#>>` (`jsonb_extract_path_text`) makes a single function call that walks binary `jsonb` **in-place** (`customer` → `address` → `city`) and only allocates the final `text` value. Chained `->` calls materialize and copy each intermediate `jsonb` sub-document (`customer`, then `address`)—noticeably slower on deep paths or large intermediate objects.

---

### 3. Containment & Existence Operators (`@>`, `<@`, `?`, `?|`, `?&`)

Declarative `jsonb` operators match nested sub-structures or top-level keys directly and integrate with GIN indexes.

![jsonb_operators_gin_mapping.svg](./attachments/jsonb_operators_gin_mapping.svg)

| Operator  | Left Type | Right Type | Description                                       | GIN Indexable                                         |
| :-------- | :-------- | :--------- | :------------------------------------------------ | :---------------------------------------------------- |
| **`@>`**  | `jsonb`   | `jsonb`    | Does left `jsonb` contain right `jsonb`?          | Yes (`jsonb_ops` & `jsonb_path_ops`)                  |
| **`<@`**  | `jsonb`   | `jsonb`    | Is left `jsonb` contained within right?           | No (unless commuted: `const <@ col` → `col @> const`) |
| **`?`**   | `jsonb`   | `text`     | Does the top-level string/key exist?              | Yes (`jsonb_ops` only)                                |
| **`?\|`** | `jsonb`   | `text[]`   | Do **any** of these top-level strings/keys exist? | Yes (`jsonb_ops` only)                                |
| **`?&`**  | `jsonb`   | `text[]`   | Do **all** of these top-level strings/keys exist? | Yes (`jsonb_ops` only)                                |

```sql
-- 1. Nested object containment (@>) — uses GIN index on payload
SELECT reference
FROM customer_orders
WHERE payload @> '{"customer": {"tier": "vip"}}';

-- 2. Array element containment
-- Uses GIN index on (payload) directly:
SELECT reference
FROM customer_orders
WHERE payload @> '{"items": [{"sku": "SKU-A1"}]}';

-- Works on an extracted sub-array (uses GIN only if indexed on (payload->'items')):
SELECT reference
FROM customer_orders
WHERE payload->'items' @> '[{"sku": "SKU-A1"}]';

-- 3. Top-level key existence (?, ?|, ?&)
SELECT reference FROM customer_orders WHERE payload ? 'is_paid';
SELECT reference FROM customer_orders WHERE payload ?| array['discount_code', 'voucher'];
SELECT reference FROM customer_orders WHERE payload ?& array['customer', 'items', 'total'];
```

> [!TIP]
> **`@>` (GIN) vs. `#>>` / `->>` (B-Tree Expression Index)**:
> Use `#>>` with a **B-Tree expression index** for hot, fixed scalar fields (faster lookups, no heap recheck, smaller index, cheaper writes, supports `<`/`>`/`ORDER BY`). Use `@>` with a **GIN index** (`jsonb_path_ops` if you don't need `?`/`?|`/`?&`) for dynamic or ad-hoc filters across many keys.

---

### 4. Unnesting JSON into Rows & Re-Aggregating Rows into JSON

PostgreSQL seamlessly bridges nested JSON documents and relational tables in both directions using set-returning functions (`LATERAL`) and JSON constructors/aggregates.

#### a. Expanding & Unnesting JSON into Relational Rows

![jsonb_unnesting_rows.svg](./attachments/jsonb_unnesting_rows.svg)

- **Arrays (`jsonb_array_elements()`)**: Expands a JSON array into one `jsonb` row per element when paired with `CROSS JOIN LATERAL` (use `LEFT JOIN LATERAL ... ON true` to keep parent rows whose array is empty or `NULL`; see [advance_query.md](./advance_query.md)):

```sql
SELECT
    o.reference,
    item->>'sku' AS sku,
    item->>'name' AS item_name,
    (item->>'qty')::int AS quantity,
    (item->>'price')::numeric AS unit_price,
    ((item->>'qty')::int * (item->>'price')::numeric) AS line_total
FROM customer_orders o
CROSS JOIN LATERAL jsonb_array_elements(o.payload->'items') AS item;
```

| reference      | sku      | item_name           | quantity | unit_price | line_total |
| :------------- | :------- | :------------------ | :------- | :--------- | :--------- |
| `ORD-2026-001` | `SKU-A1` | Mechanical Keyboard | 1        | 120.00     | 120.00     |
| `ORD-2026-001` | `SKU-B2` | USB-C Cable         | 2        | 15.50      | 31.00      |

- **Dynamic Key-Value Pairs (`jsonb_each()` vs. `jsonb_each_text()`)**: Expands top-level object entries into `(key, value)` rows with the same `->` vs. `->>` semantics:

| Function                     | Return Signature                | `value` for `"Los Angeles"`         | `value` for JSON `null`          | Best For                                                   |
| :--------------------------- | :------------------------------ | :---------------------------------- | :------------------------------- | :--------------------------------------------------------- |
| **`jsonb_each(jsonb)`**      | `SETOF (key text, value jsonb)` | `'"Los Angeles"'` (`jsonb`, quoted) | `'null'::jsonb` (not SQL `NULL`) | Nested objects/arrays kept as `jsonb` for further querying |
| **`jsonb_each_text(jsonb)`** | `SETOF (key text, value text)`  | `'Los Angeles'` (`text`, unquoted)  | SQL `NULL`                       | Scalar values compared, displayed, or cast directly        |

```sql
-- GIVEN: payload->'customer'->'address' = '{"city": "Los Angeles", "zipcode": "90001"}'
SELECT
    o.reference,
    kv.key AS address_field,
    kv.value AS address_val
FROM customer_orders o
CROSS JOIN LATERAL jsonb_each_text(o.payload#>'{customer,address}') AS kv;
```

| reference      | address_field | address_val |
| :------------- | :------------ | :---------- |
| `ORD-2026-001` | `city`        | Los Angeles |
| `ORD-2026-001` | `zipcode`     | 90001       |

- **Strongly-Typed Recordset Projection (`jsonb_to_recordset()`)**: Flattens an array of objects directly into typed SQL columns without per-field extraction:

```sql
SELECT o.reference, items.*
FROM customer_orders o
CROSS JOIN LATERAL jsonb_to_recordset(o.payload->'items') AS items(
    sku text,
    name text,
    qty integer,
    price numeric
);
```

#### b. Re-Aggregating Relational Rows into JSON

Assembling nested JSON payloads inside PostgreSQL eliminates client-side stitching and N+1 query loops.

##### Interaction

```mermaid
flowchart TD
    Rows["Relational Source Rows"] --> Target{"Aggregation Target & Strategy"}

    Target -->|"Row to JSON Object"| RowConstruct["Row-Level Constructors<br/>to_jsonb(row), jsonb_build_object(), jsonb_build_array()"]
    Target -->|"Group of Rows to Array"| ArrayAgg["Array Aggregation<br/>jsonb_agg(expr) with ORDER BY / FILTER"]
    Target -->|"Key-Value Rows to Object"| ObjectAgg["Key-Value Aggregation<br/>jsonb_object_agg(key, value)"]
    Target -->|"Hierarchical Master-Detail (1-to-N)"| Nested["Hierarchical Composition<br/>Correlated Subqueries / JOIN + GROUP BY"]
    Target -->|"Standard SQL:2016 (PG 16+)"| SQLStd["SQL/JSON Standard<br/>JSON_ARRAYAGG() / JSON_OBJECTAGG()"]

    RowConstruct --> Out["Structured JSON / JSONB Output"]
    ArrayAgg --> Out
    ObjectAgg --> Out
    Nested --> Out
    SQLStd --> Out
```

- **Row-Level Constructors**:
  - `to_jsonb(record)`: Serializes any **composite record**—(1) a table row (`to_jsonb(o)`), (2) a user-defined `CREATE TYPE` composite (`to_jsonb(ROW('Los Angeles', '90001')::address_t)`), or (3) a subquery alias (`to_jsonb(sub)`; anonymous `ROW(1, 'ORD')` falls back to `f1`, `f2` keys).
  - `jsonb_build_object(k, v, ...)`: Explicit alternating key-value object construction (keys coerced to `text`).
  - `jsonb_build_array(v1, v2, ...)`: Builds a JSONB array from arbitrary SQL expressions.
  - `jsonb_object(text[])` / `jsonb_object(keys[], values[])`: Builds a JSONB object from alternating or parallel 1D text arrays.
  - `jsonb_strip_nulls(jsonb)`: Recursively removes object keys whose values are JSON `null` (leaves array elements intact by default).

```sql
-- Whole-row & subquery serialization
SELECT to_jsonb(o) FROM customer_orders o;
SELECT to_jsonb(sub)
FROM (
    SELECT id, reference, (payload->>'total')::numeric AS total
    FROM customer_orders
) sub;
-- Output: {"id": 1, "reference": "ORD-2026-001", "total": 151.00}

-- Explicit field mapping + nested objects
SELECT jsonb_build_object(
    'order_ref', reference,
    'billed_total', (payload->>'total')::numeric,
    'is_paid', (payload->>'is_paid')::boolean,
    'meta', jsonb_build_object('generated_at', now(), 'customer_tier', payload->'customer'->>'tier')
) AS custom_order_json
FROM customer_orders;

-- Array construction & object from text arrays
SELECT jsonb_build_array(id, reference, (payload->>'total')::numeric) FROM customer_orders;
-- Output: [1, "ORD-2026-001", 151.00]

SELECT jsonb_object('{region, "North America", status, "active"}'::text[]);
SELECT jsonb_object(ARRAY['category', 'tier', 'currency'], ARRAY['electronics', 'vip', 'USD']);
-- Output: {"category": "electronics", "tier": "vip", "currency": "USD"}

-- Recursively strip keys with null values
SELECT jsonb_strip_nulls(
    jsonb_build_object('order_id', 1, 'coupon_code', NULL::text, 'discount_applied', NULL::numeric, 'status', 'completed')
);
-- Output: {"order_id": 1, "status": "completed"}
```

- **Row-to-Array Aggregation (`jsonb_agg()`)**: Supports deterministic `ORDER BY` inside the aggregate and conditional `FILTER (WHERE ...)`:
  - **Empty Set Gotcha**: Zero matching rows return SQL **`NULL`** (not `[]`)—always wrap with `COALESCE(jsonb_agg(...), '[]'::jsonb)`.
  - **`NULL` Elements Gotcha**: SQL `NULL` values become `[null]` inside the array—strip with `FILTER (WHERE col IS NOT NULL)`.

```sql
-- Aggregating objects with deterministic ORDER BY & conditional FILTER
SELECT
    payload->'customer'->>'tier' AS tier,
    COUNT(*) AS total_orders,
    COALESCE(
        jsonb_agg(
            jsonb_build_object('ref', reference, 'total', (payload->>'total')::numeric)
            ORDER BY (payload->>'total')::numeric DESC
        ) FILTER (WHERE (payload->>'total')::numeric > 100),
        '[]'::jsonb
    ) AS high_value_orders
FROM customer_orders
GROUP BY payload->'customer'->>'tier';
```

- **Key-Value Aggregation (`jsonb_object_agg(key, value)`)**: Pivots **EAV (Entity–Attribute–Value)** rows `(entity, attribute, value)` or group summaries into a JSON object (`{"vip": 120, "standard": 450}`). _(In modern PostgreSQL, a `jsonb` column often replaces EAV tables altogether.)_
  - **Duplicate Keys**: Last processed row overwrites earlier rows.
  - **`NULL` Keys Prohibited**: Raises `ERROR: field name must not be null`—guard with `WHERE key IS NOT NULL` or `COALESCE(key, 'default')`.

```sql
-- Pivot EAV settings table into one JSON object per user
SELECT user_id, jsonb_object_agg(setting_key, setting_val) AS settings_map
FROM user_settings
WHERE setting_key IS NOT NULL
GROUP BY user_id;
-- Output: 42 | {"theme": "dark", "email_alerts": "true", "timezone": "PST"}

-- Pivot grouped counts into a dictionary
SELECT jsonb_object_agg(tier, order_count) AS orders_by_tier
FROM (
    SELECT payload->'customer'->>'tier' AS tier, COUNT(*) AS order_count
    FROM customer_orders
    GROUP BY payload->'customer'->>'tier'
) sub;
```

- **Master-Detail (1-to-N) Hierarchical Patterns & API Envelopes**:
  - **Correlated Subquery (Recommended)**: Avoids outer `GROUP BY` and eliminates Cartesian explosion when assembling multiple child collections.
  - **`LEFT JOIN` + `GROUP BY` + `FILTER`**: Works cleanly for a _single_ 1-to-N child table (`FILTER (WHERE i.id IS NOT NULL)` prevents `[null]` on unmatched parents).

> [!CAUTION]
> **Cartesian Explosion Pitfall**: `LEFT JOIN`-ing two independent 1-to-N child tables (e.g., `orders LEFT JOIN order_items` AND `LEFT JOIN order_payments`) multiplies rows ($M \times N$), duplicating elements inside both `jsonb_agg()` arrays. Always use **correlated subqueries** or **pre-aggregated CTEs** for multiple child collections.

```sql
-- Pattern A (Recommended): Correlated subquery (no outer GROUP BY, no Cartesian blowup)
SELECT
    o.id,
    o.reference,
    (o.payload->>'total')::numeric AS total,
    COALESCE((
        SELECT jsonb_agg(
            jsonb_build_object(
                'sku', item->>'sku',
                'name', item->>'name',
                'line_total', (item->>'qty')::int * (item->>'price')::numeric
            )
            ORDER BY (item->>'price')::numeric DESC
        )
        FROM jsonb_array_elements(o.payload->'items') AS item
        WHERE (item->>'price')::numeric >= 20.00
    ), '[]'::jsonb) AS filtered_items
FROM customer_orders o;

-- Pattern B: Single 1-to-N relational child with LEFT JOIN + FILTER
SELECT
    o.id AS order_id,
    o.reference,
    COALESCE(
        jsonb_agg(
            jsonb_build_object('sku', i.sku, 'qty', i.quantity, 'price', i.unit_price)
            ORDER BY i.sku
        ) FILTER (WHERE i.id IS NOT NULL),
        '[]'::jsonb
    ) AS items
FROM orders o
LEFT JOIN order_items i ON i.order_id = o.id
GROUP BY o.id, o.reference;

-- Full REST / GraphQL API Envelope in one round-trip
WITH paged_orders AS (
    SELECT id, reference, payload->'customer'->>'name' AS customer_name, (payload->>'total')::numeric AS total
    FROM customer_orders
    ORDER BY id
    LIMIT 20 OFFSET 0
),
meta_stats AS (
    SELECT COUNT(*) AS total_records FROM customer_orders
)
SELECT jsonb_build_object(
    'status', 'success',
    'data', COALESCE((SELECT jsonb_agg(to_jsonb(paged_orders)) FROM paged_orders), '[]'::jsonb),
    'meta', jsonb_build_object(
        'total_count', (SELECT total_records FROM meta_stats),
        'limit', 20,
        'offset', 0,
        'timestamp', clock_timestamp()
    )
) AS api_response;
```

```json
{
  "status": "success",
  "data": [
    {
      "id": 1,
      "reference": "ORD-2026-001",
      "customer_name": "Sarah Connor",
      "total": 151.0
    }
  ],
  "meta": {
    "total_count": 1,
    "limit": 20,
    "offset": 0,
    "timestamp": "2026-09-13T19:45:00.123456+00:00"
  }
}
```

- **SQL:2016 / SQL:2023 Standard JSON Functions (PostgreSQL 16+)**:
  - `JSON_OBJECT(...)`, `JSON_ARRAYAGG(...)`, and `JSON_OBJECTAGG(...)` support explicit `RETURNING jsonb`, `ABSENT ON NULL` (default for `JSON_ARRAYAGG`), and `NULL ON NULL` (default for `JSON_OBJECT` / `JSON_OBJECTAGG`):

```sql
SELECT JSON_ARRAYAGG(
    JSON_OBJECT(
        KEY 'order_ref' VALUE reference,
        KEY 'amount' VALUE (payload->>'total')::numeric
        ABSENT ON NULL
    )
    ORDER BY (payload->>'total')::numeric DESC
    RETURNING jsonb
) AS standard_json_array
FROM customer_orders;
```

---

### 5. SQL/JSON Path Expressions (PostgreSQL 12+)

SQL/JSON Path provides compact wildcard navigation and predicate filtering without unnesting:

- `$`: Root JSON document; `.`: Child key (`$.customer.name`); `[*]`: Array wildcard; `? (...)`: Filter predicate evaluated against current item `@`.

![jsonpath_syntax_anatomy.svg](./attachments/jsonpath_syntax_anatomy.svg)

| Function / Operator                   | Return Type   | GIN Indexable | Description                                                        |
| :------------------------------------ | :------------ | :------------ | :----------------------------------------------------------------- |
| **`jsonb_path_query(target, path)`**  | `SETOF jsonb` | No            | Extracts all `jsonb` values matching the path expression.          |
| **`jsonb_path_exists(target, path)`** | `boolean`     | No            | Returns `true` if any item matches the path.                       |
| **`jsonb_path_match(target, path)`**  | `boolean`     | No            | Evaluates a boolean predicate expression against the document.     |
| **`@?` (Path exists operator)**       | `boolean`     | Yes           | Operator form of `jsonb_path_exists()`—**use in `WHERE` for GIN**. |
| **`@@` (Path predicate operator)**    | `boolean`     | Yes           | Operator form of `jsonb_path_match()`—**use in `WHERE` for GIN**.  |

```sql
-- Extract names of all items priced above 50
SELECT reference, jsonb_path_query(payload, '$.items[*] ? (@.price > 50).name') AS expensive_item
FROM customer_orders;
-- Output: ORD-2026-001 | "Mechanical Keyboard"

-- Filter using @? (exists) and @@ (predicate)
SELECT reference FROM customer_orders WHERE payload @? '$.items[*] ? (@.qty > 1)';
SELECT reference FROM customer_orders WHERE payload @@ '$.total > 100';
```

> [!TIP]
> **JSONPath Indexing Rules**:
> Always use `@?` / `@@` (not `jsonb_path_exists()` / `jsonb_path_match()`) in `WHERE` clauses so GIN indexes (`jsonb_ops` or `jsonb_path_ops`) can accelerate equality checks inside arrays (e.g., `$.items[*] ? (@.sku == "SKU-A1")`). For **range filters** on known scalars (like `$.total > 100`), GIN cannot accelerate `<`/`>`—use `(payload->>'total')::numeric > 100` with a **B-Tree expression index** instead.

---

### 6. Indexing Strategies for `jsonb`

Unindexed JSONB filters force full `Seq Scan`s across every 8 KB heap page. Match the index type to your query access pattern (see [indexing.md](./indexing.md) for GIN internals and pending lists):

#### Interaction

```mermaid
flowchart TD
    Start["How do you query your JSONB column?"] --> Q1{"Is it a known, fixed field<br/>(e.g., payload->>'user_id')?"}

    Q1 -->|"Yes"| BTree["B-Tree Expression Index<br/>CREATE INDEX ... ((payload->>'user_id'))"]
    Q1 -->|"No, dynamic/ad-hoc fields"| Q2{"Need top-level key existence (?, ?|, ?&)<br/>or only containment / JSONPath (@>, @?, @@)?"}

    Q2 -->|"Only @>, @?, @@"| PathOps["GIN (jsonb_path_ops)<br/>40-60% smaller • Faster containment lookups"]
    Q2 -->|"Need key existence AND containment"| DefaultOps["GIN (jsonb_ops - default)<br/>Full operator coverage • Larger footprint"]
```

| Index Type                 | Definition                           | Supported Operators                            | Size / Write Cost          | Best Used For                                                       |
| :------------------------- | :----------------------------------- | :--------------------------------------------- | :------------------------- | :------------------------------------------------------------------ |
| **B-Tree Expression**      | `ON t (((payload->>'k')::type))`     | `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, `UNIQUE` | Minimal / Very Low         | Known high-frequency scalar fields and range/sort queries           |
| **GIN (`jsonb_ops`)**      | `USING GIN (payload)`                | `@>`, `?`, `?\|`, `?&`, `@?`, `@@`             | Large / High               | Ad-hoc queries needing containment, JSONPath, **and** key existence |
| **GIN (`jsonb_path_ops`)** | `USING GIN (payload jsonb_path_ops)` | `@>`, `@?`, `@@` (no `?`, `?\|`, `?&`)         | ~40–60% smaller / Moderate | Dynamic containment & JSONPath queries with lower disk/write cost   |

```sql
-- 1. B-Tree Expression Index (double parentheses required around expressions)
CREATE INDEX idx_orders_customer_tier
ON customer_orders ((payload->'customer'->>'tier'));

-- WHERE expression MUST match the indexed expression & cast exactly
EXPLAIN ANALYZE
SELECT reference
FROM customer_orders
WHERE payload->'customer'->>'tier' = 'vip';

-- 2. GIN with default jsonb_ops (indexes every key, value, and array element separately)
CREATE INDEX idx_orders_payload_gin
ON customer_orders USING GIN (payload);

SELECT reference FROM customer_orders WHERE payload @> '{"is_paid": true}';
SELECT reference FROM customer_orders WHERE payload ? 'customer';

-- 3. GIN with jsonb_path_ops (hashes full root-to-value path into a single entry)
CREATE INDEX idx_orders_payload_path_ops
ON customer_orders USING GIN (payload jsonb_path_ops);
```

> [!IMPORTANT]
> **Exact Expression Match Requirement**: If a B-Tree expression index is defined on `((payload->>'total')::numeric)`, querying `WHERE payload->>'total' = '151.00'` (without `::numeric`) will **not** use the index.

---

### 7. Data Modeling Guidelines & Anti-Patterns

Use `jsonb` selectively where schemas genuinely vary; normalize core relational entities.

#### Interaction

```mermaid
flowchart TD
    Decision{"Data Structure Nature"}
    Decision -->|"Strict schema, relational joins, FKs, constraints"| Relational["Use Relational Columns<br/>(Normalized tables, FKs, CHECK constraints)"]
    Decision -->|"Variable schema, third-party payloads, sparse attributes"| JSONB_Select["Use JSONB"]
    Decision -->|"Exact text preservation, byte-for-byte replay, audit logs"| JSON_Select["Use JSON"]
```

- **Ideal `jsonb` Use Cases**:
  - **Third-Party API Payloads**: External webhooks (e.g., Stripe events, partner telemetry) whose schemas evolve outside your control.
  - **Dynamic / User-Defined Attributes**: E-commerce product variants with hundreds of category-specific specs (refresh rate, torque, fabric type).
  - **Sparse Properties**: Records where ~90% of optional attributes are empty.
- **Anti-Patterns to Avoid**:
  - **The "EAV in JSON" Escape Hatch**: Do not dump relational columns into `jsonb` to skip migrations—JSON columns cannot enforce foreign keys, primary keys, or native column constraints without trigger/expression overhead.
  - **Frequent In-Place Updates on Large Documents**: Under PostgreSQL MVCC (see [mvcc.md](./mvcc.md)), every `UPDATE` writes a **brand-new copy of the entire row**. Updating a 50 KB `jsonb` document 100 times creates 5 MB of dead tuples, driving severe table bloat and write amplification.
  - **Selecting Unneeded Massive JSON Columns (TOAST Overhead)**: Values pushing a row past ~2 KB are compressed and stored out-of-line in a hidden **TOAST** (_The Oversized-Attribute Storage Technique_) table behind an 18-byte pointer (see [row_oriented_heap.md](./row_oriented_heap.md)):
    - Running `SELECT *` forces PostgreSQL to fetch and decompress every TOAST chunk from disk and transfer megabytes over the network—omit the `jsonb` column (`SELECT id, reference FROM ...`) whenever it isn't needed.
    - Extracting a single key (`SELECT id, payload->>'status'`) avoids sending the full blob over the network, **but still detoasts and decompresses `payload` on disk/CPU**. Promote hot scalar fields on large documents to regular (or generated) columns.
