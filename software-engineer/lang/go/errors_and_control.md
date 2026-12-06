# Go Error Handling, Defer, Panic, and Recover

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [Go Blog: Working with Errors in Go 1.13](https://go.dev/blog/go1.13-errors): Error wrapping (`%w`), `errors.Is`, and error unwrapping chains
- [Go errors Package Documentation](https://pkg.go.dev/errors): `errors.New`, `errors.Is`, `errors.As`, and `errors.AsType`
- [Go Blog: Defer, Panic, and Recover](https://go.dev/blog/defer-panic-and-recover): Execution order and panic-recovery mechanics
- [types_interfaces_and_generics.md](./types_interfaces_and_generics.md): `error` interface internals and the typed-nil return pitfall
- [concurrency.md](./concurrency.md): Goroutine lifecycle and `context.Context` error propagation
- [networking_cli_and_system.md](./networking_cli_and_system.md): `os.Exit` semantics (which bypasses `defer`)

## Description

Go treats recoverable failures as explicit return values (`error`) rather than thrown exceptions, reserving `panic` and `recover` for unrecoverable invariants or boundary guards. This guide covers sentinel and wrapped errors, generic `errors.AsType` matching, LIFO `defer` cleanup, and goroutine panic boundaries.

## Concepts

### 1. Idiomatic Errors, Sentinels, and Wrapping

Functions report failures by returning `error` as their last return value, using `nil` to signify success and `%w` to build inspectable error chains.

- **Explicit Return & Inline Check**: `if r, e := f(i); e != nil { ... }` keeps normal and failure paths flat and visible.
- **Sentinel Errors**: Predeclared package-level values (`var ErrOutOfTea = errors.New("...")`) let callers branch on specific conditions.
- **Error Wrapping (`%w`) & `errors.Is`**: `fmt.Errorf("making tea: %w", ErrPower)` wraps an underlying error with context; `errors.Is(err, target)` walks the entire wrapped chain to match sentinel values reliably.

```go
package main

import (
	"errors"
	"fmt"
)

var (
	ErrOutOfTea = errors.New("no more tea available")
	ErrPower    = errors.New("can't boil water")
)

func makeTea(arg int) error {
	if arg == 2 {
		return ErrOutOfTea
	}
	if arg == 4 {
		return fmt.Errorf("making tea: %w", ErrPower)
	}
	return nil
}

func main() {
	for i := range 5 {
		if err := makeTea(i); err != nil {
			if errors.Is(err, ErrOutOfTea) {
				fmt.Println("Buy new tea!")
			} else if errors.Is(err, ErrPower) {
				fmt.Println("No power!")
			}
			continue
		}
		fmt.Println("Tea is ready!")
	}
}

// Output:
// Tea is ready!
// Tea is ready!
// Buy new tea!
// Tea is ready!
// No power!
```

---

### 2. Custom Error Types and `errors.AsType`

Custom error structs implement `Error() string` to carry structured fields, which callers extract safely from wrapped chains using generic `errors.AsType[T](err)` (Go 1.26+).

- **Custom Struct**: Implementing `func (e *argError) Error() string` satisfies the built-in `error` interface.
- **`errors.AsType[T](err)` vs. `errors.As`**: `if ae, ok := errors.AsType[*argError](err); ok` replaces pre-declaring a target variable and passing `&ae` to `errors.As(err, &ae)`, returning the typed value directly if any error in the chain matches `*argError`.

```go
package main

import (
	"errors"
	"fmt"
)

type argError struct {
	arg     int
	message string
}

func (e *argError) Error() string {
	return fmt.Sprintf("%d - %s", e.arg, e.message)
}

func f(arg int) (int, error) {
	if arg == 42 {
		return -1, fmt.Errorf("wrapped: %w", &argError{arg, "can't work with it"})
	}
	return arg + 3, nil
}

func main() {
	_, err := f(42)
	if ae, ok := errors.AsType[*argError](err); ok {
		fmt.Println("arg:", ae.arg, "msg:", ae.message)
	}
}

// Output:
// arg: 42 msg: can't work with it
```

---

### 3. Deferred Execution (`defer`)

`defer` schedules a function call to execute when its enclosing function returns (or panics), ensuring cleanup such as closing files runs even on early returns.

- **LIFO Execution Order**: Multiple `defer` statements within the same function execute in Last-In, First-Out (reverse) order.
- **Error Checking on Close**: Always check errors returned by `f.Close()` inside deferred cleanup handlers when data durability matters.
- **Bypassed by `os.Exit`**: Calling `os.Exit(code)` terminates the process immediately without running any pending `defer` calls.

```go
package main

import "fmt"

func main() {
	defer fmt.Println("First deferred (runs last)")
	defer fmt.Println("Second deferred")
	defer fmt.Println("Third deferred (runs first)")
	fmt.Println("Function body")
}

// Output:
// Function body
// Third deferred (runs first)
// Second deferred
// First deferred (runs last)
```

---

### 4. Panic, Recover, and Goroutine Boundaries

`panic` unwinds the stack of the **current goroutine** and crashes the whole process unless intercepted by `recover()` inside a `defer` running on that **same goroutine**.

- **Inline `recover()`**: Calling `recover()` inside a `defer func() { ... }()` catches a panic from the current goroutine's call stack, aborts the panicking function, and lets callers resume.
- **Goroutine Isolation Boundary**:
  - A `defer recover()` registered in `main` **cannot** catch a panic thrown inside a spawned `go func() { ... }()`.
  - Every child goroutine that could panic must install its own `defer func() { if r := recover(); r != nil { ... } }()`, otherwise an unhandled child panic crashes the entire Go process with `exit status 2`.

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	// Does NOT catch panics from child goroutines
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("Main recovered:", r)
		}
	}()

	go func() {
		// Must recover inside the same goroutine
		defer func() {
			if r := recover(); r != nil {
				fmt.Println("Child goroutine safely caught its own panic:", r)
			}
		}()
		panic("boom!")
	}()

	time.Sleep(100 * time.Millisecond)
	fmt.Println("Main: survived child panic")
}

// Output:
// Child goroutine safely caught its own panic: boom!
// Main: survived child panic
```
