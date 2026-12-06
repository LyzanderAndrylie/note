# Go Fundamentals: Types, Control Flow, Functions, and Collections

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [The Go Programming Language Specification](https://go.dev/ref/spec): Authoritative rules for types, constants, control flow, slices, maps, and type conversions
- [Go by Example](https://gobyexample.com/): Concise runnable examples of core Go syntax and standard library packages
- [types_interfaces_and_generics.md](./types_interfaces_and_generics.md): Structs, methods, interfaces, generics, and `iter.Seq` iterators
- [errors_and_control.md](./errors_and_control.md): Idiomatic `error` returns, wrapping, `defer`, `panic`, and `recover`
- [concurrency.md](./concurrency.md): Goroutines, channels, synchronization primitives, and `context.Context`

## Description

Go combines static typing, garbage collection, and minimal syntax with explicit value semantics and built-in slice/map primitives. This guide covers core values, constants, control flow, slices, maps and key comparability, functions, pointers, UTF-8 runes, type definitions/aliases, and `iota` enums.

## Concepts

### 1. Values, Variables, and Typed vs. Untyped Constants

Go distinguishes statically typed variables (zero-initialized by default) from constants whose untyped numeric literals evaluate at arbitrary precision until assigned a concrete type.

- **Variables (`var` and `:=`)**:
  - `var e int` initializes to its zero value (`0` for numerics, `""` for `string`, `false` for `bool`, `nil` for slices/maps/pointers).
  - Inside functions, `f := "apple"` declares and infers the variable type in one statement.
- **Typed vs. Untyped Constants**:
  - `const s string = "constant"` binds a concrete type immediately.
  - Untyped numeric constants (`const n = 500000000`, `const d = 3e20 / n`) perform compile-time arithmetic with arbitrary precision and adapt implicitly to the context type (`int64(d)`, `math.Sin(n)` expecting `float64`).

```go
package main

import (
	"fmt"
	"math"
)

const (
	untypedA = 1
	untypedB = 2
)

func main() {
	var e int        // zero value: 0
	f := "apple"     // inferred string
	const n = 500000000
	const d = 3e20 / n

	fmt.Println(e, f, untypedA, untypedB)
	fmt.Println(int64(d), math.Sin(n))
}

// Output:
// 0 apple 1 2
// 600000000000 -0.28470407323754404
```

---

### 2. Control Flow: `for`, `if`/`else`, and `switch`

Go uses `for` as its sole loop keyword and supports expressionless `switch` blocks and type switches without implicit case fallthrough.

- **Loop Forms (`for`)**:
  - Condition-only (`for i <= 3`), C-style three-clause (`for j := 0; j < 3; j++`), infinite (`for { ... break }`), and integer range (`for i := range 3`, Go 1.22+).
- **Conditional Statements (`if`/`else`)**:
  - Supports a short initialization statement scoped to the `if`/`else` chain (`if num := 9; num < 0 { ... }`). There is no ternary `?:` operator.
- **`switch` Variants**:
  - **Value switch**: Multiple comma-separated expressions per `case` (`case time.Saturday, time.Sunday:`); breaks automatically at the end of each matched case.
  - **Expressionless `switch {}`**: Evaluates boolean conditions cleanly as an `if`/`else if` replacement.
  - **Type switch (`switch t := i.(type)`)**: Branches on the dynamic concrete type stored in an interface.

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	for i := range 3 {
		fmt.Print(i, " ")
	}
	fmt.Println()

	switch time.Now().Weekday() {
	case time.Saturday, time.Sunday:
		fmt.Println("weekend")
	default:
		fmt.Println("weekday")
	}

	whatAmI := func(v any) {
		switch t := v.(type) {
		case bool:
			fmt.Println("bool:", t)
		case int:
			fmt.Println("int:", t)
		default:
			fmt.Printf("other: %T\n", t)
		}
	}
	whatAmI(true)
	whatAmI(42)
}

// Output (weekday depends on current day):
// 0 1 2
// weekend
// bool: true
// int: 42
```

---

### 3. Arrays, Slices, Sorting, and Built-in `range`

Arrays (`[N]T`) have fixed compile-time lengths and copy by value, whereas slices (`[]T`) are mutable views over a backing array with dynamic length and capacity.

- **Nil vs. Allocated Slices**: `var s []string` is `nil` (`s == nil`, `len(s) == 0`); `make([]string, length, cap)` pre-allocates backing storage.
- **Backing-Array Aliasing Gotcha**:
  - Slicing an array (`slc := arr[0:1]`) shares `arr` as its backing storage. Calling `append(slc, 1)` when `len(slc) < cap(slc)` **mutates `arr[1]` in place**!
  - When `len == cap` (e.g., `arr[0:3]`), `append` allocates a new larger backing array and leaves `arr` untouched. Use `copy(dst, src)` to decouple slices safely.
- **Generic `slices` & `cmp` Helpers**: `slices.Equal`, `slices.Sort`, and `slices.SortFunc(items, func(a, b T) int { return cmp.Compare(...) })` avoid reflection and `sort.Interface` boilerplate.

```go
package main

import (
	"cmp"
	"fmt"
	"slices"
)

func main() {
	arr := [3]int{1, 2, 3}
	slc := arr[0:1]          // len=1, cap=3 (shares arr)
	newSlc := append(slc, 9) // overwrites arr[1]
	fmt.Println("newSlc:", newSlc, "arr:", arr)

	fruits := []string{"peach", "banana", "kiwi"}
	slices.SortFunc(fruits, func(a, b string) int {
		return cmp.Compare(len(a), len(b))
	})
	fmt.Println("by length:", fruits)
}

// Output:
// newSlc: [1 9] arr: [1 9 3]
// by length: [kiwi peach banana]
```

---

### 4. Maps and Key Comparability

Maps (`map[K]V`) are hash tables built into the language that require comparable key types and return zero values on missing lookups unless checked with comma-ok.

- **Core Operations**: Allocate with `make(map[K]V)` or literal `map[K]V{...}`, remove with `delete(m, k)` or `clear(m)`, and compare with `maps.Equal(m1, m2)`.
- **Presence Check**: `val, ok := m[k]` distinguishes a missing key (`ok == false`) from a stored zero value.
- **Comparable vs. Unhashable Keys**:
  - Basic types, pointers, arrays, and structs whose fields are all comparable can be used directly as map keys (`map[Point]string`).
  - Slices, maps, and functions are **not comparable** and cannot be map keys.
  - **Runtime Panic Trap**: `map[any]V` compiles, but inserting an unhashable dynamic value (such as `[]int{1, 2}`) triggers `panic: runtime error: hash of unhashable type []int`.

```go
package main

import (
	"fmt"
	"maps"
)

type Point struct{ X, Y int }

func main() {
	hits := map[Point]string{
		{X: 1, Y: 2}: "Found Treasure!",
	}
	fmt.Println(hits[Point{X: 1, Y: 2}])

	_, present := hits[Point{X: 9, Y: 9}]
	fmt.Println("present:", present)

	m1 := map[string]int{"a": 1}
	m2 := map[string]int{"a": 1}
	fmt.Println("equal:", maps.Equal(m1, m2))

	// danger := make(map[any]string)
	// danger[[]int{1, 2}] = "panic" // runtime error: hash of unhashable type []int
}

// Output:
// Found Treasure!
// present: false
// equal: true
```

---

### 5. Functions, Multiple Returns, Variadic Args, Closures, and Recursion

Functions are first-class values supporting multiple return values, variadic slice parameters, lexical closures, and recursion.

- **Multiple Return Values**: Idiomatic for `(result, error)` or `(value, ok)` patterns; discard unwanted values with `_`.
- **Variadic Functions**: `func sum(nums ...int)` receives `nums` as a `[]int`; unpack an existing slice with `sum(slice...)`.
- **Closures**: Anonymous functions capture and mutate outer-scope variables across calls (e.g., stateful generators). Note that recursive anonymous functions require pre-declaring `var fib func(n int) int` before assigning the closure.

```go
package main

import "fmt"

func sum(nums ...int) int {
	total := 0
	for _, n := range nums {
		total += n
	}
	return total
}

func intSeq() func() int {
	i := 0
	return func() int {
		i++
		return i
	}
}

func main() {
	nums := []int{1, 2, 3, 4}
	fmt.Println("sum:", sum(nums...))

	next := intSeq()
	fmt.Println(next(), next())
}

// Output:
// sum: 10
// 1 2
```

---

### 6. Pointers, UTF-8 Strings, and Runes

Go passes all function arguments by value; pointers (`*T`) enable in-place mutation, while strings represent immutable UTF-8 byte slices decoded into `rune` code points.

- **Pointers (`&` and `*`)**: Passing `val` copies the value; passing `&val` to `*T` lets `*ptr = ...` modify the caller's variable directly.
- **Strings vs. Runes**:
  - A `string` is a read-only `[]byte` holding UTF-8 bytes; `len(s)` and `s[i]` measure and index **bytes**, not characters.
  - A `rune` (`int32`) represents a Unicode code point. `utf8.RuneCountInString(s)` counts characters, and `for idx, r := range s` (or `utf8.DecodeRuneInString`) iterates by UTF-8 code point with byte offsets.

```go
package main

import (
	"fmt"
	"unicode/utf8"
)

func zeroptr(iptr *int) { *iptr = 0 }

func main() {
	x := 42
	zeroptr(&x)
	fmt.Println("x:", x)

	const s = "สวัสดี"
	fmt.Println("bytes:", len(s), "runes:", utf8.RuneCountInString(s))
	for idx, r := range s {
		fmt.Printf("%#U@%d ", r, idx)
	}
	fmt.Println()
}

// Output:
// x: 0
// bytes: 18 runes: 6
// U+0E2A 'ส'@0 U+0E27 'ว'@3 U+0E31 'ั'@6 U+0E2A 'ส'@9 U+0E14 'ด'@12 U+0E35 'ี'@15
```

---

### 7. Defined Types, Type Aliases, Conversions, Assertions, and `iota` Enums

Go separates distinct defined types from transparent type aliases, requires explicit conversions between defined types, and models enums with `iota` constants.

- **Defined Type (`type MyInt int`) vs. Type Alias (`type AliasInt = int`)**:
  - **Defined type**: Creates a brand-new distinct type. You can attach methods to `MyInt`, and assigning `MyInt` to `int` requires an explicit conversion `int(defined)`.
  - **Type alias**: An exact synonym (`AliasInt` _is_ `int`). Directly assignable to `int`, prints as `int` with `%T`, and cannot have new methods added on non-local types.
- **Zero-Copy Slice Conversions & Type Assertions**:
  - Converting `Sequence` (`type Sequence []int`) to `sort.IntSlice(s)` or `[]int(s)` changes the compile-time type without allocating a new backing array.
  - Safe type assertion `str, ok := val.(string)` extracts the concrete value from an interface without panicking (`str` stays `""` if `!ok`).
- **`iota` Enums**: Declare a defined integer type (`type ServerState int`) with `const (StateIdle ServerState = iota; ...)`, and implement `String() string` (`fmt.Stringer`) for readable formatting. Passing a typed `int` variable to `transition(s ServerState)` is rejected at compile time (though untyped integer literals like `0` still convert).

| Feature            | Defined Type (`type T U`)   | Type Alias (`type T = U`)   |
| :----------------- | :-------------------------- | :-------------------------- |
| Type identity      | Distinct new type           | Identical synonym for `U`   |
| Assignable to `U`  | No (explicit `U(x)` needed) | Yes (implicitly compatible) |
| Attach new methods | Yes                         | No (unless `U` is local)    |
| `%T` printed type  | `pkg.T`                     | Underlying type `U`         |

```go
package main

import "fmt"

type MyInt int
type AliasInt = int

func (m MyInt) IsDoubleDigit() bool { return m >= 10 && m <= 99 }

type ServerState int

const (
	StateIdle ServerState = iota
	StateConnected
)

func (ss ServerState) String() string {
	return [...]string{"idle", "connected"}[ss]
}

func main() {
	var defined MyInt = 20
	var alias AliasInt = 30
	var raw int = alias // valid: alias is int
	raw = int(defined)  // explicit conversion required for defined type
	fmt.Printf("raw=%d defined=%T alias=%T doubleDigit=%v\n", raw, defined, alias, defined.IsDoubleDigit())
	fmt.Println("state:", StateConnected)

	var v any = 3
	if s, ok := v.(string); ok {
		fmt.Println("string:", s)
	} else {
		fmt.Println("not a string, zero value:", fmt.Sprintf("%q", s))
	}
}

// Output:
// raw=20 defined=main.MyInt alias=int doubleDigit=true
// state: connected
// not a string, zero value: ""
```
