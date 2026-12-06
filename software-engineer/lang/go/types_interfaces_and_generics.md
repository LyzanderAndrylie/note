# Go Structs, Methods, Interfaces, Generics, and Iterators

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [The Go Programming Language Specification — Structs, Interfaces, and Type Parameters](https://go.dev/ref/spec): Method sets, interface satisfaction, comparability, and type constraints
- [Go Blog: Range Over Function Types](https://go.dev/blog/range-functions): Design and `yield` protocol for `iter.Seq` iterators
- [fundamentals.md](./fundamentals.md): Core types, slices, maps, type conversions, and `iota` enums
- [errors_and_control.md](./errors_and_control.md): `error` interface implementations, `errors.AsType`, and panic recovery
- [concurrency.md](./concurrency.md): Empty-struct channel signals and context key pitfalls

## Description

Go models behavior and abstraction through structs, value/pointer receiver methods, implicitly satisfied interfaces, type-parameter generics, and pull/push function iterators. This guide details memory layout nuances, addressability rules, the typed-nil interface trap, slice variance with generics, tilde (`~`) approximations, and `iter.Seq`.

## Concepts

### 1. Structs, Empty Structs, and Struct Comparability

Structs aggregate fields by value, support zero-byte `struct{}` markers, and are comparable with `==` only when every field is comparable.

- **Struct Basics**: Omitted fields get zero values, pointers (`*person`) auto-dereference with `.` field access, and anonymous structs (`struct{ ... }{ ... }`) are idiomatic for table-driven tests.
- **Empty Struct (`struct{}`)**: Occupies `0` bytes (`unsafe.Sizeof(struct{}{}) == 0`), making `chan struct{}` ideal for zero-allocation signaling.
- **Struct Comparability**:
  - `==` works if all fields are basic types, arrays (`[3]int`), pointers, or other comparable structs. Pointers compare **memory addresses**, not pointed-to values.
  - Including a slice, map, or function field causes a compile error on `==`.
  - `reflect.DeepEqual(a, b)` recursively compares non-comparable fields at runtime, but uses reflection and is significantly slower than writing a typed equality method.

```go
package main

import (
	"fmt"
	"reflect"
	"unsafe"
)

type Point struct{ X, Y int }
type User struct {
	ID   int
	Tags []string
}

func main() {
	fmt.Println("empty struct size:", unsafe.Sizeof(struct{}{}))
	fmt.Println("Point ==:", Point{1, 2} == Point{1, 2})

	u1 := User{ID: 1, Tags: []string{"admin"}}
	u2 := User{ID: 1, Tags: []string{"admin"}}
	// u1 == u2 // compile error: struct containing []string cannot be compared
	fmt.Println("DeepEqual:", reflect.DeepEqual(u1, u2))
}

// Output:
// empty struct size: 0
// Point ==: true
// DeepEqual: true
```

---

### 2. Methods, Receivers, and Addressability

Methods attach functions to defined types using value receivers `(s S)` or pointer receivers `(s *S)`, where pointer receivers require an addressable receiver value when called through non-pointer containers.

- **Value vs. Pointer Receivers**: Value receivers copy the struct on each call (mutations do not persist); pointer receivers mutate the caller's struct and avoid copying large structs.
- **Map Value Addressability Gotcha**:
  - Values stored inside a `map[K]V` (e.g., `sVals := map[int]S{1: {"A"}}`) are **not addressable** because map rehashing can relocate elements in memory.
  - Calling a value-receiver method (`sVals[1].Read()`) succeeds, but calling a pointer-receiver method (`sVals[1].Write("test")`) fails to compile.
  - Store pointers (`map[int]*S`) when map entries need pointer-receiver mutation.

```go
package main

import "fmt"

type S struct{ data string }

func (s S) Read() string     { return s.data }
func (s *S) Write(str string) { s.data = str }

func main() {
	sVals := map[int]S{1: {"A"}}
	fmt.Println(sVals[1].Read())
	// sVals[1].Write("B") // compile error: cannot call pointer method on sVals[1]

	sPtrs := map[int]*S{1: {"A"}}
	sPtrs[1].Write("B")
	fmt.Println(sPtrs[1].Read())
}

// Output:
// A
// B
```

---

### 3. Interfaces, Method Sets, and the Typed-Nil Trap

Interfaces define behavior contracts satisfied implicitly without an `implements` keyword; internally an interface value is a two-word pair `(dynamic type, value pointer)`.

- **Implicit Satisfaction**: Implementing `Write(p []byte) (int, error)` on `*MyWriter` lets `&MyWriter{}` satisfy `io.Writer` for `fmt.Fprintf`.
- **Method-Set Rules**:
  - A **value receiver** `func (s S1) f()` is in the method set of both `S1` and `*S1` (so both `s1Val` and `s1Ptr` satisfy `F`).
  - A **pointer receiver** `func (s *S2) f()` is in the method set of `*S2` **only** (assigning non-pointer `S2{}` to `F` fails to compile).
  - Calling a value-receiver method through a `nil` pointer (`var p *S1; p.f()`) panics with a nil pointer dereference when Go dereferences `p` to pass a value copy.
- **Pure `nil` vs. Typed `nil` ("Golden Rule")**:
  - An interface is equal to `nil` (`j == nil`) **only when both its type and value words are `nil`**.
  - Assigning `var p *Person = nil` into `var j any = p` sets `type = *Person, value = nil`, so `j == nil` evaluates to **`false`**!
  - **Golden Rule**: Never return a typed `nil` pointer variable from a function returning `error` or another interface—always return literal `nil`.

| Receiver Type  | `T` Satisfies Interface? | `*T` Satisfies Interface? | `var i I = (*T)(nil)` -> `i == nil`? |
| :------------- | :----------------------- | :------------------------ | :----------------------------------- |
| Value `(T)`    | Yes                      | Yes                       | `false` (typed nil)                  |
| Pointer `(*T)` | No (compile error)       | Yes                       | `false` (typed nil)                  |
| Literal `nil`  | N/A                      | N/A                       | `true` (pure nil)                    |

```go
package main

import "fmt"

type Person struct{ name string }

func badError() error {
	var err *Person = nil
	return err // type=*Person, value=nil -> NOT == nil!
}

func goodError() error {
	return nil // type=nil, value=nil -> pure nil
}

func main() {
	var i any
	var p *Person = nil
	var j any = p

	fmt.Println("pure nil:", i == nil)
	fmt.Println("typed nil:", j == nil, "p == nil:", p == nil)
	fmt.Println("badError == nil:", badError() == nil)
	fmt.Println("goodError == nil:", goodError() == nil)
}

// Output:
// pure nil: true
// typed nil: false p == nil: true
// badError == nil: false
// goodError == nil: true
```

---

### 4. Composition via Struct and Interface Embedding

Go achieves composition without inheritance by embedding types directly inside structs or embedding interfaces inside other interfaces.

- **Struct Embedding**: Embedding `base` (without a field name) inside `container` promotes `base`'s fields and methods (`co.num`, `co.describe()`) onto `container`, automatically bestowing interface satisfaction (`var d describer = co`) onto the outer struct.
- **Interface Embedding**: Combining `reader` and `writer` inside `readWriter` creates a composite contract satisfied by any type implementing both sets of methods.

```go
package main

import "fmt"

type reader interface{ read() string }
type writer interface{ write(string) }
type readWriter interface {
	reader
	writer
}

type doc struct{ content string }

func (d *doc) read() string     { return d.content }
func (d *doc) write(s string)   { d.content = s }

func main() {
	var rw readWriter = &doc{content: "initial"}
	fmt.Println(rw.read())
	rw.write("updated")
	fmt.Println(rw.read())
}

// Output:
// initial
// updated
```

---

### 5. Generics, Slice Variance, Tilde (`~`) Approximations, and Generic Methods

Type parameters (`[T Constraint]`) write type-safe polymorphic code without runtime boxing, manual slice copying, or per-type method duplication.

#### a. Slice-of-Concrete vs. Slice-of-Interface Variance

In Go, `[]B` **cannot** be passed to a function expecting `[]A` even when `B` implements interface `A`, because `[]A` holds two-word interface fat pointers while `[]B` holds contiguous `B` structs. Using `[T A](items []T)` generates specialized code for `[]B` directly with zero allocations.

#### b. Strict `[]T` vs. Approximation `~[]T`

A strict constraint `[S []int]` rejects custom slice types like `type MyNumbers []int`. Prefixing with `~` (`[S ~[]int]` or `[S ~[]E, E any]`) matches any type whose **underlying type** is `[]E`.

- **Syntax Constraint**: `~` is only legal inside type-parameter or constraint interfaces—never in regular function parameters (`func Bad(s ~[]int)`) or variable declarations.

#### c. Generic Methods (Go 1.27+)

Prior to Go 1.27, methods could not declare their own independent type parameters beyond the receiver's type parameters, forcing separate methods like `Int32N`, `Int64N`, and `IntN`. Go 1.27 allows type parameters directly on methods (`func (r *Self) N[T any](n T) T`).

```go
package main

import "fmt"

type A interface{ MethodA() }
type B struct{ Name string }

func (b B) MethodA() { fmt.Println("B:", b.Name) }

func Process[T A](items []T) {
	for _, it := range items {
		it.MethodA()
	}
}

type MyNumbers []int

func PrintGenericSlice[S ~[]E, E any](s S) {
	fmt.Printf("len=%d vals=%v\n", len(s), s)
}

type Self struct{}

func (r *Self) N[T any](n T) T { return n }

func main() {
	Process([]B{{Name: "Alice"}, {Name: "Bob"}})
	PrintGenericSlice(MyNumbers{1, 2, 3})

	r := &Self{}
	fmt.Println(r.N(int32(10)), r.N(int64(20)))
}

// Output:
// B: Alice
// B: Bob
// len=3 vals=[1 2 3]
// 10 20
```

---

### 6. Range-over-Function Iterators

Go iterators (`iter.Seq[T]` = `func(yield func(T) bool)`) integrate custom containers and lazy/infinite sequences directly with `for ... range`.

- **Yield Protocol**: The iterator invokes `yield(v)` for each element. If the caller's loop hits `break` or `return`, `yield(v)` returns `false`, signaling the iterator to stop cleanly.
- **Lazy & Infinite Sequences**: Iterators compute values on demand without allocating intermediate slices (e.g., `genFib()`).
- **Standard Library Helpers**: `slices.Collect(seq)` materializes any `iter.Seq[T]` into a slice, while helpers like `strings.SplitSeq("go-by-example", "-")` iterate substrings without pre-allocating a `[]string`.

```go
package main

import (
	"fmt"
	"iter"
	"slices"
	"strings"
)

func genFib() iter.Seq[int] {
	return func(yield func(int) bool) {
		a, b := 0, 1
		for {
			if !yield(a) {
				return
			}
			a, b = b, a+b
		}
	}
}

func main() {
	for n := range genFib() {
		if n >= 10 {
			break
		}
		fmt.Print(n, " ")
	}
	fmt.Println()

	parts := slices.Collect(strings.SplitSeq("go-by-example", "-"))
	fmt.Println("parts:", parts)
}

// Output:
// 0 1 1 2 3 5 8
// parts: [go by example]
```
