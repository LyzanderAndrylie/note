# PostgreSQL Arrays: Types, Operators, Functions & Indexing

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 7, 2026                |
| Last Updated  | Dec 7, 2026                |

## References

- [PostgreSQL Official Documentation: Section 8.15. Arrays](https://www.postgresql.org/docs/current/arrays.html): Array column declarations, literal syntax, 1-based subscripting, slicing, and storage rules
- [PostgreSQL Official Documentation: Section 9.19. Array Functions and Operators](https://www.postgresql.org/docs/current/functions-array.html): Complete reference for array operators (`@>`, `<@`, `&&`, `||`) and built-in array functions
- [PostgreSQL Official Documentation: Section 9.24. Row and Array Comparisons](https://www.postgresql.org/docs/current/functions-comparisons.html): `ANY` / `SOME` and `ALL` array comparison semantics and `NULL` handling
- [PostgreSQL Official Documentation: `intarray` Module](https://www.postgresql.org/docs/current/intarray.html): Specialized functions, boolean queries (`@@`), and GIN/GiST operator classes for non-null 1D `integer[]`
- [indexing.md](./indexing.md): GIN inverted index internals (`array_ops`, pending list, `fastupdate`), B-Tree limits, and index selection
- [json.md](./json.md): Comparing native PostgreSQL arrays against `jsonb` arrays

## Description

A **PostgreSQL array** is a native, homogeneously typed, variable-length (and optionally multi-dimensional) collection stored directly inside a single table column; every built-in, user-defined, enum, composite, and domain type automatically has a corresponding array type (`<type>[]`). It solves the overhead of creating a separate join table for simple ordered or set-like multi-valued attributes—such as tags, feature flags, permission scopes, or small numeric series—while supporting native set operators and GIN indexing.

## Concepts

### 1. Array Declaration, Literals & Storage Model

Every PostgreSQL data type `T` has a companion array type `T[]` (internally named `_T`, e.g., `_int4` for `integer[]`).

- **Declaration Syntax**: Append `[]` to any base type (`text[]`, `integer[]`, `uuid[]`) or use the SQL-standard `ARRAY` keyword (`integer ARRAY`).
- **Unenforced Dimensions & Bounds**: PostgreSQL parses size and dimension hints like `integer[3]` or `text[2][2]` for SQL-standard compatibility, **but completely ignores them at runtime**—the column accepts any length and any number of dimensions.
- **Rectangular Multi-Dimensional Arrays**: Nested arrays must have identical lengths along every dimension; jagged arrays like `ARRAY[[1, 2], [3]]` raise an error.
- **Two Literal Syntaxes**:
  - **Array constructor** (`ARRAY[...]`): Evaluates SQL expressions, handles quoting naturally, and is preferred in queries. Empty arrays require an explicit cast (`ARRAY[]::text[]`).
  - **String literal** (`'{...}'`): Compact format used in `COPY`, `DEFAULT`, and text I/O. Elements containing commas, braces, backslashes, whitespace, or the literal word `NULL` must be double-quoted; unquoted `NULL` (case-insensitive) means SQL `NULL`.
- **Storage & TOAST**: Stored as a `varlena` value containing a header (number of dimensions, null-bitmap flag, element type OID, dimension sizes, and lower bounds) followed by packed elements. Large arrays are automatically compressed and/or stored out-of-line in TOAST tables.

```sql
CREATE TABLE articles (
    id      BIGSERIAL PRIMARY KEY,
    title   TEXT NOT NULL,
    tags    TEXT[] NOT NULL DEFAULT '{}',       -- empty array default
    ratings INTEGER[]                           -- nullable array column
);

-- Inserting via ARRAY[...] constructor vs string literal '{...}'
INSERT INTO articles (title, tags, ratings) VALUES
    ('PG Arrays',   ARRAY['postgres', 'sql', 'indexing'], ARRAY[5, 4, 5]),
    ('Edge Cases',  '{"multi word", "NULL", NULL, ""}',   '{10, 20}');
-- Note in row 2:
--   "NULL" -> the 4-character string 'NULL'
--   NULL   -> SQL NULL element
--   ""     -> empty string ''

-- Multi-dimensional arrays must be rectangular
SELECT ARRAY[[1, 2], [3, 4]];       -- {{1,2},{3,4}}
-- SELECT ARRAY[[1, 2], [3]];       -- ERROR: multidimensional arrays must have array expressions with matching dimensions

-- Empty array constructor requires an explicit type cast
SELECT ARRAY[]::integer[];          -- {}
```

---

### 2. Subscripting, Slicing & Modifying Elements

PostgreSQL arrays are **1-based by default**, unlike most programming languages and unlike `jsonb` arrays (which are 0-based; see [json.md](./json.md)).

- **Single-Element Access**: `arr[1]` returns the first element. Out-of-bounds subscripts return `NULL` rather than throwing an error.
- **Slicing (`arr[lower:upper]`)**: Both bounds are **inclusive**, and the result is always an array of the same dimensionality (even for a 1-element slice). Omit either bound for open-ended slices (`arr[:2]`, `arr[2:]`). Out-of-range slices clamp silently or return `'{}'`.
- **Custom Lower Bounds**: An array literal can specify a non-1 starting index (e.g., `'[0:2]={10,20,30}'::int[]`), though standard array constructors and functions always produce 1-based arrays. Use `array_lower(arr, 1)` and `array_upper(arr, 1)` if custom bounds may exist.
- **Updating Elements**: You can assign a single index (`SET tags[1] = 'pg'`), assign a slice, or use functional helpers (`array_append`, `array_prepend`, `array_remove`, `array_replace`). Assigning past the current upper bound automatically pads intervening slots with `NULL`.

> [!WARNING]
> **Negative Subscripts Do Not Index From the End**: Unlike Python or `jsonb` (`arr -> -1`), `tags[-1]` in PostgreSQL looks up index `-1` (returning `NULL` on a normal 1-based array), **not** the last element. Use `tags[array_upper(tags, 1)]` or `tags[cardinality(tags)]` for 1-based 1D arrays.

```sql
-- Subscripting and slicing (1-based, inclusive bounds)
WITH sample(a) AS (VALUES (ARRAY['a', 'b', 'c', 'd']))
SELECT
    a[1]        AS first_elem,   -- 'a'
    a[4]        AS last_elem,    -- 'd'
    a[99]       AS out_of_range, -- NULL
    a[2:3]      AS mid_slice,    -- {b,c}
    a[:2]       AS prefix,       -- {a,b}
    a[3:]       AS suffix        -- {c,d}
FROM sample;

-- Updating in place (creates a new tuple under MVCC)
UPDATE articles
SET tags[1] = 'postgresql'
WHERE id = 1;

-- Assigning beyond current length pads gaps with NULL
-- Given tags = '{a,b}', setting tags[4] = 'd' produces '{a,b,NULL,d}'
UPDATE articles
SET tags[4] = 'd'
WHERE id = 1;

-- Append, remove, and replace elements
UPDATE articles
SET tags = array_append(tags, 'tips')
WHERE id = 1;

UPDATE articles
SET tags = array_remove(tags, 'sql')       -- removes ALL occurrences of 'sql'
WHERE id = 1;

UPDATE articles
SET tags = array_replace(tags, 'pg', 'postgres')
WHERE id = 1;
```

---

### 3. Array Operators

PostgreSQL provides three groups of native array operators: **lexicographical comparisons**, **set-like containment/overlap**, and **concatenation**.

| Operator | Category    | Description                                                  | Example                          | Result      | GIN Indexable (`array_ops`) |
| :------- | :---------- | :----------------------------------------------------------- | :------------------------------- | :---------- | :-------------------------- |
| `=`      | Comparison  | Exact element-by-element equality (same order & values)      | `ARRAY[1,2] = ARRAY[1,2]`        | `true`      | Yes                         |
| `<>`     | Comparison  | Not equal                                                    | `ARRAY[1,2] <> ARRAY[2,1]`       | `true`      | No                          |
| `<`      | Comparison  | Lexicographically less than                                  | `ARRAY[1,2,3] < ARRAY[1,2,4]`    | `true`      | No (B-Tree only)            |
| `>`      | Comparison  | Lexicographically greater than                               | `ARRAY[1,4,3] > ARRAY[1,2,4]`    | `true`      | No (B-Tree only)            |
| `<=`     | Comparison  | Lexicographically less than or equal                         | `ARRAY[1,2] <= ARRAY[1,2,0]`     | `true`      | No (B-Tree only)            |
| `>=`     | Comparison  | Lexicographically greater than or equal                      | `ARRAY[1,4,3] >= ARRAY[1,4,3]`   | `true`      | No (B-Tree only)            |
| `@>`     | Containment | Left array contains all elements of right array              | `ARRAY[1,4,3] @> ARRAY[3,1,3]`   | `true`      | **Yes**                     |
| `<@`     | Containment | Left array is contained by right array                       | `ARRAY[2,7] <@ ARRAY[1,7,4,2,6]` | `true`      | **Yes**                     |
| `&&`     | Overlap     | Arrays share at least one non-`NULL` element                 | `ARRAY[1,4,3] && ARRAY[2,1]`     | `true`      | **Yes**                     |
| `\|\|`   | Concat      | Array-to-array, element-to-array, or array-to-element concat | `ARRAY[1,2] \|\| ARRAY[3,4]`     | `{1,2,3,4}` | No                          |

#### Key Semantics & Gotchas

- **Order & Duplicates Ignored by `@>`, `<@`, `&&`**: Containment and overlap treat arrays as **sets** and flatten multi-dimensional arrays. `ARRAY[1, 2] @> ARRAY[2, 2, 1]` is `true`.
- **`NULL` Elements in Comparisons vs. Containment**:
  - In **equality/ordering (`=`, `<`, `>`)**, PostgreSQL treats two `NULL` elements at the same position as **equal**, and treats `NULL` as **greater than** any non-`NULL` element (`ARRAY[1, NULL] = ARRAY[1, NULL]` is `true`; `ARRAY[1, NULL] > ARRAY[1, 999]` is `true`).
  - In **containment/overlap (`@>`, `<@`, `&&`)**, `NULL` elements are **never matched**: `ARRAY[1, NULL] @> ARRAY[NULL]::int[]` is `false`, and `ARRAY[NULL]::int[] && ARRAY[NULL]::int[]` is `false`.
- **Empty Array Identity**: Every array contains the empty array (`ARRAY[1, 2] @> '{}'::int[]` is `true`, and `'{}'::int[] @> '{}'::int[]` is `true`), while overlap with an empty array is always `false` (`ARRAY[1, 2] && '{}'::int[]` is `false`).
- **`||` with `NULL` Operands**:
  - Concatenating an array with a **`NULL` array** returns the non-`NULL` array (`ARRAY[1, 2] || NULL::int[]` → `{1,2}`), unlike text `||` which yields `NULL`.
  - Concatenating an array with a **`NULL` element** appends `NULL` into the array (`ARRAY[1, 2] || NULL::int` → `{1,2,NULL}`).
  - Concatenating two `NULL` arrays yields `NULL`.

```sql
-- Containment (@>), contained-by (<@), and overlap (&&)
SELECT ARRAY['pg', 'sql', 'gin'] @> ARRAY['gin', 'pg'];   -- true  (order ignored)
SELECT ARRAY['pg', 'gin']       <@ ARRAY['pg', 'sql'];   -- false ('gin' missing)
SELECT ARRAY['pg', 'sql']       && ARRAY['go', 'sql'];   -- true  ('sql' overlaps)

-- NULL behavior differences
SELECT ARRAY[1, NULL] =  ARRAY[1, NULL];                 -- true  (NULLs equal in =)
SELECT ARRAY[1, NULL] >  ARRAY[1, 999];                  -- true  (NULL sorts highest)
SELECT ARRAY[1, NULL] @> ARRAY[NULL]::int[];             -- false (NULL never matches in @>)
SELECT ARRAY[NULL]::int[] && ARRAY[NULL]::int[];         -- false (NULL never matches in &&)

-- Concatenation (||)
SELECT 1 || ARRAY[2, 3];                                 -- {1,2,3}
SELECT ARRAY[1, 2] || 3;                                 -- {1,2,3}
SELECT ARRAY[1, 2] || ARRAY[3, 4];                       -- {1,2,3,4}
SELECT ARRAY[1, 2] || NULL::int[];                       -- {1,2}      (NULL array ignored)
SELECT ARRAY[1, 2] || NULL::int;                         -- {1,2,NULL} (NULL element appended)
SELECT ARRAY[1, 2] || ARRAY[[3, 4], [5, 6]];             -- {{1,2},{3,4},{5,6}} (N-1 dim + N dim)
```

---

### 4. `ANY` / `ALL` Comparisons vs. Containment Operators

The `expression op ANY (array)` (or synonym `SOME`) and `expression op ALL (array)` constructs evaluate a scalar `expression` against every element of an array using **any comparison operator** (`=`, `<>`, `<`, `>`, `LIKE`, `ILIKE`, `~`).

- **`ANY` (`SOME`)**: Returns `true` if **at least one** element satisfies `expression op element`. Returns `false` for an empty array. Returns `NULL` if no element is `true` and at least one comparison yields `NULL`.
- **`ALL`**: Returns `true` if **every** element satisfies `expression op element`. Returns `true` vacuously for an empty array. Returns `false` if any element is `false`; otherwise returns `NULL` if any element is `NULL`.
- **The `<> ALL` + `NULL` Trap**: If an array contains a `NULL` element, `'x' <> ALL(ARRAY['a', NULL])` evaluates to `NULL` (falsy in `WHERE`), mirroring the classic `NOT IN (..., NULL)` pitfall. Filter `NULL`s or use `NOT (arr @> ARRAY['x'])` instead.
- **GIN Indexability Gap**: A standard GIN index on `tags` accelerates `tags @> ARRAY['postgres']`, **not** `'postgres' = ANY(tags)`. Always rewrite `val = ANY(col)` to `col @> ARRAY[val]` when querying an indexed array column.
- **When `ANY` Shines**: Pattern matching (`title ILIKE ANY(ARRAY['%pg%', '%sql%'])`) and passing a parameterized list from application code (`WHERE id = ANY($1::bigint[])`)—where `id` is a scalar indexed by a B-Tree, so PostgreSQL converts `= ANY($1)` into an efficient **B-Tree index scan** without needing dynamic `IN ($1, $2, ...)` placeholders.

#### Interaction

```mermaid
flowchart TD
    Start["Choose Array Matching Pattern"] --> Q1{"Filtering scalar column against a parameter list?"}
    Q1 -->|"Yes (e.g. id in list)"| ScalarAny["Use scalar_col = ANY($1::type[]) (uses B-Tree on scalar_col)"]
    Q1 -->|"No (filtering an array column)"| Q2{"Exact element membership or subset check?"}
    Q2 -->|"Single or all elements must exist"| Contains["Use array_col @> ARRAY[...] (uses GIN index)"]
    Q2 -->|"At least one element overlaps"| Overlap["Use array_col && ARRAY[...] (uses GIN index)"]
    Q2 -->|"Pattern / range match (LIKE, ILIKE, >)"| Q3{"Need wildcard or range per element?"}
    Q3 -->|"Scalar pattern vs array of patterns"| PatternAny["Use col ILIKE ANY(patterns) or EXISTS + unnest()"]
    Q3 -->|"Array elements match a pattern"| Unnest["Use EXISTS (SELECT 1 FROM unnest(array_col) AS e WHERE e ILIKE '...')"]
```

```sql
-- 1. Filtering an array column: prefer @> over = ANY for GIN index usage
-- SLOW (cannot use GIN index on articles.tags):
SELECT id FROM articles WHERE 'postgres' = ANY(tags);

-- FAST (uses GIN index idx_articles_tags_gin):
SELECT id FROM articles WHERE tags @> ARRAY['postgres'];

-- 2. Filtering a scalar PK/indexed column with a driver-bound array parameter:
-- FAST (uses B-Tree index on articles.id):
SELECT id, title FROM articles WHERE id = ANY(ARRAY[1, 5, 42]);

-- 3. Pattern matching with ILIKE ANY
SELECT id, title
FROM articles
WHERE title ILIKE ANY(ARRAY['%postgres%', '%array%']);

-- 4. NULL trap with <> ALL vs NOT (@>)
SELECT 'x' <> ALL(ARRAY['a', NULL]);               -- NULL (falsy in WHERE!)
SELECT NOT (ARRAY['a', NULL] @> ARRAY['x']);       -- true (safe against NULL elements)
```

---

### 5. Essential Array Functions, `unnest` & `array_agg`

PostgreSQL ships a rich library of functions for inspecting, transforming, flattening, and aggregating arrays.

| Function                                               | Return Type | Purpose & Key Gotcha                                                                               |
| :----------------------------------------------------- | :---------- | :------------------------------------------------------------------------------------------------- |
| `cardinality(arr)`                                     | `integer`   | Total element count across all dimensions; returns **`0`** for `'{}'` (prefer over `array_length`) |
| `array_length(arr, dim)`                               | `integer`   | Length of dimension `dim`; returns **`NULL`** for `'{}'` (classic pitfall)                         |
| `array_ndims(arr)`                                     | `integer`   | Number of dimensions (`NULL` for `'{}'`)                                                           |
| `array_lower(arr, dim)` / `array_upper(arr, dim)`      | `integer`   | Lower / upper index bound of dimension `dim`                                                       |
| `array_position(arr, elem [, start])`                  | `integer`   | First 1-based index of `elem` (matches `NULL` unlike `@>`); `array_positions` returns all          |
| `array_append(arr, elem)` / `array_prepend(elem, arr)` | `anyarray`  | Append or prepend a single element                                                                 |
| `array_cat(arr1, arr2)`                                | `anyarray`  | Concatenate two arrays (equivalent to `\|\|`)                                                      |
| `array_remove(arr, elem)`                              | `anyarray`  | Remove **all** elements equal to `elem` (also removes `NULL`s if `elem IS NULL`)                   |
| `array_replace(arr, old, new)`                         | `anyarray`  | Replace **all** elements equal to `old` with `new`                                                 |
| `trim_array(arr, n)`                                   | `anyarray`  | Remove the last `n` elements (PostgreSQL 14+)                                                      |
| `array_shuffle(arr)` / `array_sample(arr, n)`          | `anyarray`  | Random permutation / `n`-element sample without replacement (PostgreSQL 16+)                       |
| `string_to_array(text, delim [, null_str])`            | `text[]`    | Split string into array (`string_to_array('', ',')` returns `'{}'`)                                |
| `array_to_string(arr, delim [, null_str])`             | `text`      | Join elements into string; **skips `NULL`s** unless `null_str` is provided                         |
| `unnest(arr)`                                          | `SETOF T`   | Expand array into rows; add `WITH ORDINALITY` to keep 1-based element positions                    |
| `array_agg(expr [ORDER BY ...])`                       | `T[]`       | Aggregate rows into an array; returns **`NULL`** (not `'{}'`) when 0 rows match                    |

> [!TIP]
> **Always Wrap `array_agg` in `COALESCE` When Empty Arrays Are Expected**: `SELECT array_agg(tag) FROM ... WHERE false` returns SQL `NULL`, not `'{}'`. Use `COALESCE(array_agg(tag) FILTER (WHERE tag IS NOT NULL), '{}')` to guarantee a non-null array without `NULL` elements.

```sql
-- 1. cardinality() vs array_length() on an empty array
SELECT
    cardinality('{}'::text[])     AS card_empty,  -- 0
    array_length('{}'::text[], 1) AS len_empty;   -- NULL!

-- 2. Unnest preserving element order with WITH ORDINALITY
SELECT a.id, elem.tag, elem.pos
FROM articles a
CROSS JOIN LATERAL unnest(a.tags) WITH ORDINALITY AS elem(tag, pos)
ORDER BY a.id, elem.pos;

-- 3. Parallel multi-array unnest (zips arrays by position, padding shorter ones with NULL)
SELECT *
FROM unnest(ARRAY['a', 'b', 'c'], ARRAY[10, 20]) AS t(letter, score);
-- ('a', 10), ('b', 20), ('c', NULL)

-- 4. Deduplicate and sort an array via unnest + ARRAY(subquery)
SELECT ARRAY(
    SELECT DISTINCT elem
    FROM unnest(ARRAY['sql', 'pg', 'sql', 'gin']) AS elem
    ORDER BY elem
);  -- {gin,pg,sql}

-- 5. Aggregate rows into an ordered array with COALESCE + FILTER
SELECT
    author_id,
    COALESCE(array_agg(title ORDER BY id DESC) FILTER (WHERE title IS NOT NULL), '{}') AS titles
FROM articles
GROUP BY author_id;

-- 6. String <-> Array conversion
SELECT string_to_array('a,b,,d', ',', '');         -- {a,b,NULL,d}
SELECT array_to_string(ARRAY['a', NULL, 'c'], ','); -- 'a,c' (NULL skipped)
```

---

### 6. Indexing Arrays & Data Modeling Trade-Offs

Choosing the right index—or deciding whether to use a native array at all—depends on query operators, element cardinality, and referential integrity needs (see [indexing.md](./indexing.md) for GIN internals).

#### a. Index Options for Array Columns

- **GIN (`array_ops`, default)**: Decomposes each array into its individual non-`NULL` elements and maps each element to a posting list of heap `ctid`s.
  - **Accelerates**: `@>`, `<@`, `&&`, and `=`.
  - **Does NOT accelerate**: `val = ANY(arr)`, `ILIKE ANY(arr)`, `arr[1] = 'x'`, or `cardinality(arr) > 3`.
  - **Write Trade-Off**: Higher insert/update cost; uses `fastupdate = on` pending list by default (see [indexing.md](./indexing.md)).
- **B-Tree**: Indexes the entire array as a single lexicographical value.
  - **Accelerates**: Whole-array `=`, `<`, `<=`, `>`, `>=`, `ORDER BY arr`.
  - **Does NOT accelerate**: Element-level `@>`, `<@`, `&&`.
- **`intarray` Contrib Extension (`gin__int_ops` / `gist__int_ops`)**: Specialized index operator classes and operators for **1D `integer[]` columns containing no `NULL`s**.
  - Adds boolean query matching via `@@` (e.g., `ids @@ '10 & (20 | !30)'::query_int`), `sort(int[])`, `uniq(int[])`, and intersection `&` / difference `-` operators.
  - **Limitation**: Rejects `NULL` elements and multi-dimensional arrays with an error.
- **Expression B-Tree**: If you frequently filter by a fixed position (e.g., `tags[1]`) or length (`cardinality(tags)`), create a targeted expression index `ON articles ((tags[1]))` or `ON articles (cardinality(tags))`.

```sql
-- 1. Default GIN index for containment (@>, <@) and overlap (&&)
CREATE INDEX idx_articles_tags_gin ON articles USING gin (tags);

-- Queries accelerated by idx_articles_tags_gin:
SELECT id FROM articles WHERE tags @> ARRAY['postgres', 'gin'];
SELECT id FROM articles WHERE tags && ARRAY['postgres', 'mysql'];
SELECT id FROM articles WHERE tags <@ ARRAY['postgres', 'sql', 'gin', 'tips'];

-- 2. Expression B-Tree index for fixed-position or length queries
CREATE INDEX idx_articles_primary_tag ON articles ((tags[1]));
SELECT id FROM articles WHERE tags[1] = 'postgres';

-- 3. intarray extension for high-performance 1D non-null integer[]
CREATE EXTENSION IF NOT EXISTS intarray;
CREATE INDEX idx_docs_cat_ids_gin ON docs USING gin (category_ids gin__int_ops);

-- Boolean query on integer[] (must contain 10 AND either 20 or NOT 30)
SELECT id FROM docs WHERE category_ids @@ '10 & (20 | !30)'::query_int;
```

#### b. Native Array vs. `jsonb` Array vs. Normalized Join Table

| Criterion                   | Native Array (`T[]`)                            | `jsonb` Array (`jsonb`)                       | Normalized Join Table                       |
| :-------------------------- | :---------------------------------------------- | :-------------------------------------------- | :------------------------------------------ |
| **Element Typing**          | Strict homogeneous SQL type (`int`, `uuid`, …)  | Heterogeneous (mix strings, numbers, objects) | Strict SQL column types                     |
| **Foreign Key Constraints** | Not supported                                   | Not supported                                 | Full `FOREIGN KEY` + `ON DELETE CASCADE`    |
| **Subscript Base**          | **1-based** (`arr[1]`)                          | **0-based** (`arr -> 0`)                      | N/A (rows, optional `position` column)      |
| **Per-Element Updates**     | Rewrites whole row/TOAST value                  | Rewrites whole row/TOAST value                | Updates single join row (minimal write amp) |
| **Storage Compactness**     | Most compact (native binary representation)     | Larger (JSONB type tags & offsets)            | Row header overhead (23+ bytes/row)         |
| **GIN Query Operators**     | `@>`, `<@`, `&&`, `=`                           | `@>`, `<@`, `?`, `?\|`, `?&`, `@?`, `@@`      | Standard B-Tree joins & `IN` / `EXISTS`     |
| **Best Fit**                | Homogeneous tags, small ID/scope lists, vectors | Nested objects, polymorphic API payloads      | Many-to-many entities needing FKs or stats  |
