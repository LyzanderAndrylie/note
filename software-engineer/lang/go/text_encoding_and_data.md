# Go Strings, Templates, Regex, Encoding, Time, and SQL

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [Go encoding/json Package Documentation](https://pkg.go.dev/encoding/json): Struct tags (`omitempty`, `omitzero`), `Marshal`/`Unmarshal`, and streaming `Decoder`/`Encoder`
- [Go database/sql Package Documentation](https://pkg.go.dev/database/sql): Connection pools, `QueryRow`, `Rows` lifecycle, and SQL transactions
- [Go time Package Documentation](https://pkg.go.dev/time): Reference-time layout formatting (`Mon Jan 2 15:04:05 MST 2006`) and Unix epochs
- [types_interfaces_and_generics.md](./types_interfaces_and_generics.md): Structs, reflection caveats, and `io.Writer` / `io.Reader` interfaces
- [io_and_filesystem.md](./io_and_filesystem.md): File/stream I/O primitives backing encoders and decoders
- [concurrency.md](./concurrency.md): Goroutines and channels used in async streaming JSON decoding

## Description

Go's standard library includes cohesive packages for text processing, formatting, cryptographic hashing, base64/URL parsing, reference-layout time handling, JSON/XML serialization, and SQL database access. This guide covers those utilities alongside `omitempty` vs. `omitzero` (Go 1.24+), async `json.Decoder` streaming, and reflective `database/sql` scanning.

## Concepts

### 1. String Utilities, Formatting Verbs, Templates, and Regex

Go handles string manipulation via `strings`, printf-style formatting via `fmt`, dynamic rendering via `text/template` (or `html/template`), and regular expressions via `regexp`.

- **`strings` & `fmt` Verbs**: `strings` provides pure functions (`Contains`, `Split`, `Join`, `Replace`, etc.), while `fmt.Sprintf`/`Printf` formats arbitrary values using verb specifiers.
- **`text/template`**: Parses `{{.}}`, `{{.FieldName}}` (exported struct fields or any map keys), `{{if . -}} ... {{else -}} ... {{end}}`, and `{{range .}}...{{end}}`. Wrap global template initialization in `template.Must(...)` so parse failures panic immediately at startup.
- **`regexp`**: Precompile patterns once with `regexp.MustCompile` (avoiding `Compile` inside hot loops); supports `MatchString`, `FindStringSubmatch`, `FindAllString`, and `ReplaceAllString`.

| `fmt` Verb | Purpose                      | Example Output (`struct{x int}{1}`) |
| :--------- | :--------------------------- | :---------------------------------- |
| `%v`       | Default value format         | `{1}`                               |
| `%+v`      | Struct with field names      | `{x:1}`                             |
| `%#v`      | Go-syntax representation     | `main.point{x:1}`                   |
| `%T`       | Concrete Go type             | `main.point`                        |
| `%q`       | Double-quoted escaped string | `"string"`                          |
| `%p`       | Pointer address in hex       | `0xc000...`                         |

```go
package main

import (
	"fmt"
	"os"
	"regexp"
	"strings"
	"text/template"
)

func main() {
	fmt.Println(strings.Join([]string{"a", "b"}, "-"))

	t := template.Must(template.New("list").Parse("Items:{{range .}} {{.}}{{end}}\n"))
	t.Execute(os.Stdout, []string{"Go", "Typst"})

	re := regexp.MustCompile(`p([a-z]+)ch`)
	fmt.Println("match:", re.FindString("peach punch"), "sub:", re.FindStringSubmatch("peach"))
}

// Output:
// a-b
// Items: Go Typst
// match: peach sub: [peach ea]
```

---

### 2. Numbers, PRNG (`math/rand/v2`), URLs, Hashing, and Base64

Standard library packages cover numeric conversions, modern v2 pseudorandom generation, URL decomposition, SHA-256 digests, and standard/URL-safe Base64 encoding.

- **Numbers (`strconv`)**: `strconv.Atoi`, `strconv.ParseInt(s, base, bitSize)`, and `strconv.ParseFloat(s, 64)` parse strings into numbers with explicit error checks.
- **PRNG (`math/rand/v2`)**: `rand.IntN(100)` and `rand.Float64()` use a fast, automatically seeded global generator; pass `rand.New(rand.NewPCG(seed1, seed2))` for deterministic reproducible sequences.
- **URLs (`net/url`)**: `url.Parse(raw)` splits `Scheme`, `User` (`Username()`/`Password()`), `Host` (split port with `net.SplitHostPort`), `Path`, `Fragment`, and `RawQuery` (parsed into `map[string][]string` via `url.ParseQuery`).
- **SHA-256 & Base64**: `sha256.New()` computes hashes (`Sum(nil)`); `encoding/base64` provides `StdEncoding` (`+`/`/`) and `URLEncoding` (`-`/`_`).

```go
package main

import (
	"crypto/sha256"
	b64 "encoding/base64"
	"fmt"
	"math/rand/v2"
	"net/url"
	"strconv"
)

func main() {
	n, _ := strconv.Atoi("135")
	r := rand.New(rand.NewPCG(42, 1024))
	fmt.Println("parsed:", n, "seeded rand:", r.IntN(100))

	u, _ := url.Parse("postgres://user:pass@host.com:5432/path?k=v#f")
	fmt.Println("scheme:", u.Scheme, "user:", u.User.Username(), "query k:", u.Query().Get("k"))

	h := sha256.Sum256([]byte("sha256 this string"))
	fmt.Printf("sha256: %x\n", h[:4])

	enc := b64.URLEncoding.EncodeToString([]byte("abc123!?"))
	fmt.Println("b64url:", enc)
}

// Output:
// parsed: 135 seeded rand: 94
// scheme: postgres user: user query k: v
// sha256: a75a7d6d
// b64url: YWJjMTIzIT8=
```

---

### 3. Time, Epoch, and Reference-Layout Formatting

`time.Time` handles instants, durations (`Sub`, `Add`), Unix timestamps (`Unix`, `UnixMilli`, `UnixNano`), and pattern-based formatting/parsing using Go's fixed reference timestamp.

- **Reference Time Layout**: Instead of `%Y-%m-%d` specifiers, Go formats and parses using the exact reference instant **`Mon Jan 2 15:04:05 MST 2006`** (e.g., `"2006-01-02"`, `"3:04PM"`, or built-in `time.RFC3339`).
- **Epoch Conversions**: `now.Unix()`, `now.UnixMilli()`, and `now.UnixNano()` convert to integers; `time.Unix(sec, nsec)` reconstructs a `time.Time`.

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	t, err := time.Parse(time.RFC3339, "2026-12-06T15:04:05+07:00")
	if err != nil {
		panic(err)
	}
	fmt.Println("custom:", t.Format("Mon Jan _2 15:04:05 2006"))
	fmt.Println("unix:", t.Unix())
}

// Output:
// custom: Sun Dec  6 15:04:05 2026
// unix: 1796544245
```

---

### 4. JSON Encoding, `omitempty` vs. `omitzero`, Async Streaming Decode, and XML

`encoding/json` serializes exported struct fields via reflection and struct tags, while streaming `json.Decoder` instances can parse fragmented payloads arriving asynchronously over pipes or channels.

#### a. `omitempty` vs. `omitzero` (Go 1.24+)

Only **exported** (capitalized) struct fields are marshaled. While `omitempty` leaves non-pointer nested structs and zero `time.Time` values in the output, `omitzero` checks zero values and `IsZero()` methods.

| Field Type                  | `json:"...,omitempty"` | `json:"...,omitzero"` (Go 1.24+) |
| :-------------------------- | :--------------------- | :------------------------------- |
| Basic (`string`, `int`)     | Omitted when zero      | Omitted when zero                |
| Nested struct (`Detail{}`)  | **Kept** (never empty) | **Omitted** when zero-valued     |
| `time.Time{}` (zero time)   | **Kept** (struct type) | **Omitted** (calls `IsZero()`)   |
| Pointer (`*Detail` = `nil`) | Omitted when `nil`     | Omitted when `nil`               |

#### b. Streaming Async JSON Decode (`io.Pipe` vs. `ChanReader`)

`json.NewDecoder(r).Decode(&v)` reads incrementally and blocks until a complete JSON value (e.g., matching closing `}`) arrives, even across split fragments.

- **Do Not Use `*bytes.Buffer` Across Goroutines**: `bytes.Buffer` is not thread-safe (causing data races) and immediately returns `io.EOF` whenever the decoder catches up to the writer.
- **`io.Pipe()` (Unbuffered Synchronous Pipe)**: `pr, pw := io.Pipe()` safely blocks `Decode` until chunks are written and stops on `pw.Close()`.
- **Non-Blocking `ChanReader` Adapter**: When the producer pushes `[]byte` chunks into a buffered channel (`make(chan []byte, 10)`) without waiting on the consumer, wrap `<-chan []byte` in a tiny `Read([]byte)` adapter returning `io.EOF` when the channel closes.
- **Gotchas**:
  - `dec.Buffered()` recovers any bytes `json.Decoder` read ahead past the end of a JSON object if non-JSON bytes follow.
  - Decode concatenated objects (`{"a":1}{"a":2}`) by looping `dec.Decode(&v)` until `io.EOF`; decode huge arrays (`[{...},{...}]`) by consuming `[` with `dec.Token()`, looping `for dec.More() { dec.Decode(&v) }`, and reading `]` with `dec.Token()`.
- **XML (`encoding/xml`)**: Mirrors JSON tags with XML attributes (`id,attr`), nested element paths (`parent>child`), and `xml.Name`.

```go
package main

import (
	"encoding/json"
	"fmt"
	"io"
	"time"
)

type Detail struct {
	Name string `json:"name,omitempty"`
}

type Config struct {
	EmptyStruct Detail    `json:"empty_struct,omitempty"`
	ZeroStruct  Detail    `json:"zero_struct,omitzero"`
	EmptyTime   time.Time `json:"empty_time,omitempty"`
	ZeroTime    time.Time `json:"zero_time,omitzero"`
}

type Event struct {
	ID   int    `json:"id"`
	Name string `json:"name"`
}

func main() {
	b, _ := json.Marshal(Config{})
	fmt.Println("omitzero vs omitempty:", string(b))

	pr, pw := io.Pipe()
	go func() {
		defer pw.Close()
		pw.Write([]byte(`{"id":1,`))
		pw.Write([]byte(`"name":"streamed"}`))
	}()

	dec := json.NewDecoder(pr)
	for {
		var ev Event
		if err := dec.Decode(&ev); err == io.EOF {
			break
		} else if err != nil {
			panic(err)
		}
		fmt.Printf("decoded: %+v\n", ev)
	}
}

// Output:
// omitzero vs omitempty: {"empty_struct":{},"empty_time":"0001-01-01T00:00:00Z"}
// decoded: {ID:1 Name:streamed}
```

---

### 5. Relational Databases with `database/sql`

`database/sql` provides a driver-agnostic database handle (`sql.DB`), connection pooling, single/multi-row scanning, ACID transactions, and the foundation for tag-based reflective row decoders.

- **Connection & Lifecycle**: `sql.Open(driver, dsn)` initializes a lazy pool; call `db.Ping()` to verify connectivity and `defer db.Close()`.
- **Single-Row & Multi-Row Queries**:
  - `db.QueryRow(query, args...).Scan(&dest...)` matches selected column order 1-to-1 and works cleanly with `INSERT ... RETURNING id, created_at`.
  - `rows, err := db.Query(...)` requires `defer rows.Close()` (to avoid connection leaks), scanning inside `for rows.Next()`, and checking `rows.Err()` after the loop.
- **Transactions**: Start with `tx, err := db.Begin()`, immediately schedule `defer tx.Rollback()` (a safe no-op after `tx.Commit()`), execute all reads/updates on `tx`, and finish with `tx.Commit()`.
- **Dynamic Tag Decoding (How `sqlx`/ORMs Work)**: Validate `reflect.ValueOf(dest)` is a pointer to a struct (`v.Kind() == reflect.Ptr && v.Elem().Kind() == reflect.Struct`), map `field.Tag.Get("db")` to struct field indices, inspect `rows.Columns()`, and pass `v.Field(idx).Addr().Interface()` pointers (or a `&discard` pointer for unmapped columns) to `rows.Scan(scanArgs...)`.

```go
package main

import (
	"database/sql"
	"fmt"
	"reflect"
	"strings"
)

func purchaseProduct(db *sql.DB, productID int64, qty int) error {
	tx, err := db.Begin()
	if err != nil {
		return err
	}
	defer tx.Rollback() // Safe no-op if Commit succeeds

	var stock int
	if err := tx.QueryRow(`SELECT stock FROM products WHERE id = ?`, productID).Scan(&stock); err != nil {
		return err
	}
	if stock < qty {
		return fmt.Errorf("insufficient stock: have %d, need %d", stock, qty)
	}
	if _, err := tx.Exec(`UPDATE products SET stock = ? WHERE id = ?`, stock-qty, productID); err != nil {
		return err
	}
	return tx.Commit()
}

func decodeRow(rows *sql.Rows, dest any) error {
	v := reflect.ValueOf(dest)
	if v.Kind() != reflect.Ptr || v.Elem().Kind() != reflect.Struct {
		return fmt.Errorf("destination must be a pointer to a struct")
	}
	v = v.Elem()
	t := v.Type()

	cols, err := rows.Columns()
	if err != nil {
		return err
	}
	tagIdx := make(map[string]int, t.NumField())
	for i := range t.NumField() {
		tag := t.Field(i).Tag.Get("db")
		if tag == "" {
			tag = strings.ToLower(t.Field(i).Name)
		}
		tagIdx[tag] = i
	}

	scanArgs := make([]any, len(cols))
	for i, col := range cols {
		if idx, ok := tagIdx[col]; ok {
			scanArgs[i] = v.Field(idx).Addr().Interface()
		} else {
			var discard any
			scanArgs[i] = &discard
		}
	}
	return rows.Scan(scanArgs...)
}
```
