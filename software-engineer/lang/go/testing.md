# Go Testing: `go test`, GoMock, and Gomega

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 8, 2026                |
| Last Updated  | Dec 8, 2026                |

## References

- [Go `testing` Package Documentation](https://pkg.go.dev/testing): Official API reference for `testing.T`, subtests, cleanup hooks, fuzzing, and `go test` flags
- [Go `testing/synctest` Package Documentation](https://pkg.go.dev/testing/synctest): Deterministic virtualized-clock bubbles for testing concurrent code (stable in Go 1.25+)
- [uber-go/mock Repository (`v0.6.0`)](https://github.com/uber-go/mock): Actively maintained GoMock framework (`go.uber.org/mock`) and `mockgen` CLI replacing archived `golang/mock`
- [go.uber.org/mock/gomock Package Documentation](https://pkg.go.dev/go.uber.org/mock/gomock): Official API reference for `Controller`, `Call`, matchers (`Cond`, `Eq`, `Any`), and `InOrder`
- [onsi/gomega Repository (`v1.44.0`)](https://github.com/onsi/gomega): Gomega matcher and assertion library source, changelog, and helper subpackages
- [Gomega Official Documentation](https://onsi.github.io/gomega/): Complete guide to `NewWithT`, synchronous/asynchronous assertions, built-in matchers, `gstruct`, `ghttp`, and custom matchers
- [benchmarking.md](./benchmarking.md): Go built-in benchmarking (`testing.B`, `b.Loop`) and statistical comparison with `benchstat`
- [profiling.md](./profiling.md): Capturing and analyzing CPU, heap, goroutine, block, and mutex profiles with `pprof`
- [networking_cli_and_system.md](./networking_cli_and_system.md): Quick overview of Go HTTP, CLI flags, logging, and basic table-driven tests
- [concurrency.md](./concurrency.md): Goroutines, channels, `sync` primitives, and `context.Context` cancellation patterns
- [types_interfaces_and_generics.md](./types_interfaces_and_generics.md): Implicit interfaces and generics that enable clean dependency injection for mocking
- [errors_and_control.md](./errors_and_control.md): Error wrapping (`%w`), `errors.Is`, and `errors.As` checked by Gomega error matchers

## Description

Go pairs its built-in `testing` package and `go test` runner with third-party libraries for mocking and expressive assertions without requiring an alternative test runner. This guide covers idiomatic `go test` workflows alongside **GoMock** (`go.uber.org/mock` **v0.6.0**) for compile-time-safe interface mocks and **Gomega** (`github.com/onsi/gomega` **v1.44.0**) for readable synchronous and asynchronous assertions.

## Concepts

### 1. Core `go test` Workflow, Lifecycle, and CLI Flags

Go compiles `*_test.go` files only during `go test`, executing exported `TestXxx(t *testing.T)` functions with built-in subtest isolation, parallel scheduling, race detection, and coverage reporting.

- **Package Naming**:
  - **White-box (`package orders`)**: Lives in the same package and can access unexported functions, types, and fields.
  - **Black-box (`package orders_test`)**: Tests only the exported public API, prevents circular imports with helper packages, and mirrors how external callers use the package.
- **Failure & Lifecycle Helpers**:
  - `t.Errorf(...)` / `t.Error(...)` record a failure and keep running; `t.Fatalf(...)` / `t.Fatal(...)` abort the current test goroutine immediately (never call `t.Fatal*` from a child goroutine).
  - `t.Helper()` marks helper functions so failure line numbers point to the caller instead of the helper body.
  - `t.Cleanup(fn)` registers teardown callbacks executed in LIFO order after the test and all of its subtests finish—prefer it over `defer` inside helper constructors.
  - `t.TempDir()`, `t.Setenv(k, v)`, `t.Chdir(dir)` (Go 1.24+), and `t.Context()` (Go 1.24+, canceled just before `t.Cleanup` runs) provide automatically scoped test resources.
- **Table-Driven Subtests & Parallelism**:
  - Define a slice (or map) of named test cases and run each via `t.Run(tc.name, func(t *testing.T) { ... })` so individual cases can be filtered (`-run=TestOrder/invalid_qty`) and reported cleanly.
  - Calling `t.Parallel()` pauses the test/subtest until non-parallel siblings finish, then runs it concurrently up to `-parallel` (default `GOMAXPROCS`). Do not combine `t.Parallel()` with `t.Setenv()` or `t.Chdir()`.
- **Suite Setup (`TestMain`)**: Define `func TestMain(m *testing.M)` for one-time package setup/teardown (e.g., spinning up a test container), calling `os.Exit(m.Run())` (or letting `m.Run()` exit cleanly after cleanup).
- **Deterministic Concurrency (`testing/synctest`, Go 1.25+)**: `synctest.Test(t, func(t *testing.T) { ... })` runs concurrent logic in an isolated bubble with a fake clock that advances instantaneously once all goroutines in the bubble are durably blocked, paired with `synctest.Wait()`.

| Flag                       | Purpose                                                                        | Example                                         |
| :------------------------- | :----------------------------------------------------------------------------- | :---------------------------------------------- |
| `-v`                       | Streams every test name, subtest status, and `t.Log` output                    | `go test -v ./...`                              |
| `-run <regex>`             | Runs only tests/subtests matching the `/`-delimited regular expression         | `go test -v -run='TestPlaceOrder/out_of_stock'` |
| `-count=1`                 | Bypasses the Go test result cache (or repeats tests `N` times with `-count=N`) | `go test -count=1 ./...`                        |
| `-race`                    | Enables the runtime data race detector (essential for concurrent/mock tests)   | `go test -race ./...`                           |
| `-cover` / `-coverprofile` | Computes statement coverage and exports an HTML-viewable profile               | `go test -coverprofile=cover.out ./...`         |
| `-shuffle=on`              | Randomizes test execution order to expose hidden cross-test shared state       | `go test -shuffle=on ./...`                     |
| `-timeout <d>`             | Overrides the default `10m` per-package test binary timeout                    | `go test -timeout=30s ./...`                    |
| `-failfast`                | Stops starting new tests after the first failure                               | `go test -failfast ./...`                       |
| `-short`                   | Sets `testing.Short() == true` so tests can skip slow integration checks       | `go test -short ./...`                          |

```go
package mathutil_test

import (
	"testing"
)

func add(a, b int) int { return a + b }

func TestAdd(t *testing.T) {
	t.Parallel()

	cases := []struct {
		name string
		a, b int
		want int
	}{
		{name: "positive", a: 2, b: 3, want: 5},
		{name: "negative", a: -4, b: 1, want: -3},
	}

	for _, tc := range cases {
		t.Run(tc.name, func(t *testing.T) {
			t.Parallel()
			if got := add(tc.a, tc.b); got != tc.want {
				t.Errorf("add(%d, %d) = %d; want %d", tc.a, tc.b, got, tc.want)
			}
		})
	}
}
```

---

### 2. Library Versions and Setup (`gomock` & `gomega`)

Keep both testing libraries pinned in `go.mod` and prefer Go 1.24+'s `tool` directive so every developer and CI runner generates mocks with the exact same `mockgen` version.

| Library | Module Path              | Latest Version (Checked Dec 2026) | Repository                                      | Role                                                        |
| :------ | :----------------------- | :-------------------------------- | :---------------------------------------------- | :---------------------------------------------------------- |
| GoMock  | `go.uber.org/mock`       | **`v0.6.0`** (Aug 2025)           | [uber-go/mock](https://github.com/uber-go/mock) | Code-generated interface mocks and strict call verification |
| Gomega  | `github.com/onsi/gomega` | **`v1.44.0`**                     | [onsi/gomega](https://github.com/onsi/gomega)   | Expressive sync/async matchers and readable failure diffs   |

- **Legacy Migration Notes**:
  - `github.com/golang/mock` is archived; replace all imports (`github.com/golang/mock/gomock` -> `go.uber.org/mock/gomock`) and CLI installs with `go.uber.org/mock`.
  - In Gomega, `gomega.NewWithT(t)` replaced the deprecated `gomega.NewGomegaWithT(t)`.

```shell
# Add GoMock runtime and Gomega assertion library to go.mod
go get go.uber.org/mock@v0.6.0
go get github.com/onsi/gomega@v1.44.0

# Go 1.24+: pin mockgen as a module-scoped tool dependency in go.mod
go get -tool go.uber.org/mock/mockgen@v0.6.0

# Run the pinned mockgen binary without global PATH drift
go tool mockgen -version

# Alternative (pre-Go 1.24 or global install)
go install go.uber.org/mock/mockgen@v0.6.0
```

> [!TIP]
> Pinning `mockgen` with `go get -tool go.uber.org/mock/mockgen@v0.6.0` lets you write `//go:generate go tool mockgen ...` so `go generate ./...` produces identical output across machines and CI without separate tool installation steps.

---

### 3. Interface Mocking with GoMock (`go.uber.org/mock` v0.6.0)

GoMock generates mock implementations of Go interfaces ahead of time via `mockgen` and enforces expected calls, arguments, call counts, and ordering through a `gomock.Controller`.

#### a. Code Generation with `mockgen`

`mockgen` supports three inspection modes and a `-typed` flag that eliminates untyped `any` arguments in `.Return()`, `.Do()`, and `.DoAndReturn()`.

- **Source Mode (`-source=file.go`)**: Parses a Go source file directly (fast, zero compilation needed, works for local files, supports generic interfaces).
- **Reflect Mode (`mockgen <import_path> <Interface1,Interface2>`)**: Builds and reflects a temporary program to inspect exported interfaces from any package, including third-party or standard-library packages (e.g., `io Reader,Writer`).
- **Archive Mode (`-archive=pkg.a`, added in `v0.6.0`)**: Generates mocks directly from compiled Go package archive (`.a`) files—useful in Bazel/custom build systems without source-level package loading.
- **Typed Mocks (`-typed`)**: Generates strongly typed `*MockFooMethodCall` wrappers so passing the wrong return type or wrong `DoAndReturn` signature fails at **compile time** rather than panicking at test runtime.

| `mockgen` Flag               | Default | Effect                                                                             |
| :--------------------------- | :------ | :--------------------------------------------------------------------------------- |
| `-typed`                     | `false` | Emits compile-time type-safe `.Return()`, `.Do()`, and `.DoAndReturn()` methods    |
| `-source <file>`             | `""`    | Source file containing interfaces to mock (source mode)                            |
| `-destination <file>`        | stdout  | Output path for the generated mock file                                            |
| `-package <name>`            | auto    | Package name for the generated file (use the same package or a `mocks` subpackage) |
| `-mock_names <I=MockName>`   | `MockI` | Overrides generated struct names (comma-separated `Old=New` pairs)                 |
| `-exclude_interfaces <list>` | `""`    | Comma-separated interface names to skip in source mode                             |
| `-archive <file.a>`          | `""`    | Generates mocks from a compiled package archive (introduced in `v0.6.0`)           |
| `-build_constraint <expr>`   | `""`    | Adds a `//go:build` constraint to the top of the generated file                    |

```go
package billing

import "context"

//go:generate go tool mockgen -typed -source=gateway.go -destination=mock_gateway_test.go -package=billing

type ChargeRequest struct {
	OrderID     string
	AmountCents int64
}

type PaymentGateway interface {
	Charge(ctx context.Context, req ChargeRequest) (receiptID string, err error)
	Refund(ctx context.Context, receiptID string) error
}
```

#### b. Controller Lifecycle, Matchers, Actions, Call Counts, and Ordering

Every generated mock is bound to a `*gomock.Controller`, which verifies that no unexpected calls happened and all expected call counts were satisfied.

```mermaid
sequenceDiagram
    participant Test as "go test Subtest"
    participant Ctrl as "gomock.Controller"
    participant Mock as "MockPaymentGateway"
    participant SUT as "OrderService (SUT)"

    Test->>Ctrl: "gomock.NewController(t)"
    Note over Ctrl: "Registers ctrl.Finish() via t.Cleanup"
    Test->>Mock: "NewMockPaymentGateway(ctrl)"
    Test->>Mock: "EXPECT().Charge(...).Return(...).Times(1)"
    Test->>SUT: "Checkout(ctx, order)"
    SUT->>Mock: "Charge(ctx, req)"
    Mock->>Ctrl: "RecordCall & match arguments/order"
    Ctrl-->>Mock: "Matched Call (runs Return / DoAndReturn)"
    Mock-->>SUT: "receiptID, nil"
    SUT-->>Test: "result, nil"
    Test->>Ctrl: "Subtest ends -> t.Cleanup calls ctrl.Finish()"
    Ctrl-->>Test: "Fail t if any expected call was not satisfied"
```

- **Controller Creation**:
  - `ctrl := gomock.NewController(t)` automatically registers `ctrl.Finish()` via `t.Cleanup` (available since Go 1.14+); explicit `defer ctrl.Finish()` is no longer required unless you need verification to happen mid-test before subsequent code runs.
  - `ctrl, ctx := gomock.WithContext(t.Context(), t)` returns a derived `context.Context` that cancels immediately if a mock fails inside a background goroutine, preventing hung tests.
- **Argument Matchers**:
  - Raw values passed to `EXPECT().Method(val)` are wrapped in `gomock.Eq(val)` automatically.
  - Use `gomock.Cond[T](func(x T) bool)` for concise type-safe custom assertions without writing a full `gomock.Matcher` struct.
- **Actions**:
  - `.Return(vals...)`: Returns static values (compile-time checked when generated with `-typed`).
  - `.Do(fn)`: Runs side effects (e.g., mutating an output argument or signaling a channel) before returning `.Return(...)` values.
  - `.DoAndReturn(fn)`: Dynamically computes and returns values from the call arguments.
  - `.SetArg(index, value)`: Mutates a pointer, slice, or map parameter at positional `index` (useful for `io.Reader` or `json.Unmarshal`-style out parameters).
- **Call Counts & Ordering**:
  - Default expectation is `.Times(1)`. Override with `.AnyTimes()`, `.MinTimes(n)`, `.MaxTimes(n)`, or `.Times(0)` (forbids calling the method).
  - `gomock.InOrder(call1, call2, call3)` enforces strict chronological order across one or more mocks; `.After(prevCall)` declares partial ordering between two specific calls.

| Matcher                             | Matches When                                                                                           |
| :---------------------------------- | :----------------------------------------------------------------------------------------------------- |
| `gomock.Any()`                      | Any value of any type                                                                                  |
| `gomock.Eq(x)`                      | `reflect.DeepEqual(actual, x)` is true (default for literal arguments)                                 |
| `gomock.Not(x)`                     | Wrapped matcher or literal value does **not** match                                                    |
| `gomock.Nil()`                      | Actual value is `nil` (typed or untyped)                                                               |
| `gomock.Len(n)`                     | Length of slice, map, array, string, or channel equals `n`                                             |
| `gomock.AssignableToTypeOf(x)`      | Actual value is assignable to the type of `x` (e.g., `reflect.TypeOf((*context.Context)(nil)).Elem()`) |
| `gomock.Cond(func(x T) bool)`       | Generic predicate returns `true` for argument of type `T`                                              |
| `gomock.All(m1, m2)` / `AnyOf(...)` | All matchers match (`AND`) / at least one matcher matches (`OR`)                                       |
| Custom `gomock.Matcher`             | Struct implementing `Matches(x any) bool` and `String() string` (optional `Got(got any) string`)       |

```go
package billing

import (
	"context"
	"testing"

	"go.uber.org/mock/gomock"
)

func TestMockExpectations(t *testing.T) {
	ctrl := gomock.NewController(t)
	gw := NewMockPaymentGateway(ctrl)

	// 1. Type-safe predicate via gomock.Cond + dynamic return via DoAndReturn
	first := gw.EXPECT().
		Charge(gomock.Any(), gomock.Cond(func(req ChargeRequest) bool {
			return req.OrderID == "ord-42" && req.AmountCents == 1999
		})).
		DoAndReturn(func(_ context.Context, req ChargeRequest) (string, error) {
			return "rcpt-" + req.OrderID, nil
		}).
		Times(1)

	// 2. Enforce ordering with gomock.InOrder (or .After(first))
	second := gw.EXPECT().
		Refund(gomock.Any(), "rcpt-ord-42").
		Return(nil).
		Times(1)

	gomock.InOrder(first, second)

	// Exercise the mock directly to demonstrate call flow
	rcpt, err := gw.Charge(t.Context(), ChargeRequest{OrderID: "ord-42", AmountCents: 1999})
	if err != nil {
		t.Fatalf("unexpected error: %v", err)
	}
	if err := gw.Refund(t.Context(), rcpt); err != nil {
		t.Fatalf("unexpected refund error: %v", err)
	}
}
```

---

### 4. Expressive Assertions with Gomega (`github.com/onsi/gomega` v1.44.0)

Gomega is a standalone matcher and assertion library that attaches directly to `*testing.T` via `gomega.NewWithT(t)`, giving readable failure diffs, composable matchers, and first-class asynchronous polling without needing Ginkgo.

#### a. Integrating Gomega into `go test`

- **Constructor**: Create `g := gomega.NewWithT(t)` inside each test or subtest. Never share a single `g` across sibling `t.Run` subtests—each subtest must wrap its own `t` so failures are attributed to the right subtest and parallel runs stay race-free.
- **Import Style**:
  - **Qualified import (`"github.com/onsi/gomega"`)**: Preferred in standard `go test` files to avoid polluting the package namespace (`g := gomega.NewWithT(t)`, `g.Expect(x).To(gomega.Equal(y))`).
  - **Dot import (`. "github.com/onsi/gomega"`)**: Reduces boilerplate in matcher-heavy test suites (`g := NewWithT(t)`, `g.Expect(x).To(Equal(y))`), though you must still call `g.Expect(...)` / `g.Eventually(...)` rather than the global functions.
- **Multi-Return Convenience**: Passing a multi-return call directly into `g.Expect(fetchUser()).To(Equal(want))` automatically verifies that **every extra return value is zero/nil** (such as a trailing `error`) before running the matcher on the first value.
- **`To` vs `Should` / `NotTo` vs `ShouldNot`**: Identical in behavior (`To`/`NotTo` are idiomatic on `Expect`; `Should`/`ShouldNot` read naturally on `Eventually`/`Consistently`).

#### b. Core Built-In Matchers and Structural Composition

Gomega matchers compose freely: container and field matchers accept nested matchers anywhere an expected value is accepted.

| Category         | Common Matchers                                                                                                                      | Behavior & Gotchas                                                                                                                                                                            |
| :--------------- | :----------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Equality**     | `Equal(x)`, `BeEquivalentTo(x)`, `BeIdenticalTo(x)`, `BeComparableTo(x, opts...)`                                                    | `Equal` is strict on types (`int(1)` != `int64(1)`); `BeComparableTo` uses `google/go-cmp` diffs                                                                                              |
| **Errors**       | `Succeed()`, `HaveOccurred()`, `MatchError(expected)`                                                                                | `MatchError` checks `errors.Is` unwrapping, error string, nested string matcher, or `func(error) bool`                                                                                        |
| **Truth/Zero**   | `BeTrue()`, `BeFalse()`, `BeNil()`, `BeZero()`, `BeEmpty()`                                                                          | `BeNil()` handles typed-nil interfaces/pointers cleanly                                                                                                                                       |
| **Numbers/Time** | `BeNumerically(op, val, threshold...)`, `BeTemporally(op, t, threshold...)`                                                          | `v1.44.0` fixes signed vs unsigned integer comparisons and respects `threshold` for `"=="` on floats                                                                                          |
| **Strings/Data** | `ContainSubstring`, `HavePrefix`, `MatchRegexp`, `MatchJSON`, `MatchYAML`, `MatchXML`                                                | `v1.44.0`: `MatchJSON` compares integers beyond $\pm 2^{53}$ exactly; `MatchYAML` checks all YAML docs; `MatchXML` compares namespace URIs                                                    |
| **Collections**  | `HaveLen(n)`, `ContainElement(m)`, `ContainElements(...)`, `ConsistOf(...)`, `HaveExactElements(...)`, `HaveKey`, `HaveKeyWithValue` | `ConsistOf` ignores order; `HaveExactElements` enforces exact order (`v1.44.0` fixes 0-based extra-index reporting); `HaveKeyWithValue` matches if _any_ matching key yields a matching value |
| **Structs**      | `HaveField(path, m)`, `gstruct.MatchFields`, `gstruct.MatchAllFields`, `gstruct.PointTo`                                             | `HaveField` supports dot paths and zero-arg methods (`"User.FullName()"`)                                                                                                                     |
| **Channels**     | `Receive(&dst)`, `BeSent(val)`, `BeClosed()`                                                                                         | Non-blocking on `Expect`; polls cleanly inside `Eventually`                                                                                                                                   |
| **Combinators**  | `And(...)`, `Or(...)`, `Not(m)`, `SatisfyAll(...)`, `SatisfyAny(...)`, `WithTransform(fn, m)`                                        | `WithTransform` projects a value before applying a matcher; `HaveValue(m)` dereferences pointers                                                                                              |

```go
package billing_test

import (
	"errors"
	"fmt"
	"testing"

	"github.com/onsi/gomega"
	"github.com/onsi/gomega/gstruct"
)

var ErrInsufficientFunds = errors.New("insufficient funds")

type Receipt struct {
	ID          string
	AmountCents int64
	Tags        []string
}

func TestGomegaMatchers(t *testing.T) {
	g := gomega.NewWithT(t)

	rcpt := &Receipt{
		ID:          "rcpt-101",
		AmountCents: 2500,
		Tags:        []string{"card", "usd"},
	}

	// Struct path + collection + numeric matchers
	g.Expect(rcpt).To(gomega.And(
		gomega.HaveField("ID", gomega.HavePrefix("rcpt-")),
		gomega.HaveField("AmountCents", gomega.BeNumerically(">=", 2000)),
		gomega.HaveField("Tags", gomega.ConsistOf("usd", "card")),
	))

	// Partial struct matching with gstruct (ignores unlisted fields)
	g.Expect(rcpt).To(gstruct.PointTo(gstruct.MatchFields(gstruct.IgnoreExtras, gstruct.Fields{
		"ID":          gomega.Equal("rcpt-101"),
		"AmountCents": gomega.BeNumerically("==", 2500),
	})))

	// Wrapped error matching via errors.Is semantics
	wrapped := fmt.Errorf("checkout failed: %w", ErrInsufficientFunds)
	g.Expect(wrapped).To(gomega.MatchError(ErrInsufficientFunds))
	g.Expect(wrapped).To(gomega.MatchError(gomega.ContainSubstring("checkout failed")))
}
```

#### c. Asynchronous Assertions (`Eventually` and `Consistently`)

Use `g.Eventually` to wait for state convergence in asynchronous workflows (channels, background workers, HTTP endpoints) and `g.Consistently` to verify an invariant remains true over a time window.

- **Defaults**: `Eventually` defaults to `1s` timeout and `10ms` polling interval; `Consistently` defaults to `100ms` duration and `10ms` polling interval. Override explicitly with `.WithTimeout(d)` and `.WithPolling(d)` so tests do not rely on implicit timings.
- **Multi-Assertion `func(g Gomega)` Pattern**: Pass `func(g gomega.Gomega) { ... }` and call **`g.Expect(...)` on the inner parameter `g`** (never the outer `g` from `NewWithT(t)`!). The inner `g` records assertion failures as retryable poll attempts rather than immediately failing the test.
- **Context Cancellation**: Chain `.WithContext(ctx)` (e.g., `t.Context()`) so cancellation aborts polling immediately instead of waiting for the full timeout. If the polled function has signature `func(g Gomega, ctx context.Context)` (or `func(ctx context.Context) T`), Gomega forwards `ctx` automatically.
- **Stability Check (`.MustPassRepeatedly(n)`)**: Requires `n` consecutive passing polls before `Eventually` succeeds, filtering transient flickers.
- **Short-Circuiting (`gomega.StopTrying(msg)`)**: Return or wrap `gomega.StopTrying("permanent failure")` inside the polled function to abort `Eventually` immediately on unrecoverable errors.
- **`Eventually` vs. `testing/synctest`**: Prefer `testing/synctest` (Go 1.25+) for deterministic, instantaneous unit tests of in-process timers and goroutines; use Gomega `Eventually` when polling real external I/O (HTTP servers, databases, OS processes).

```go
package worker_test

import (
	"context"
	"sync/atomic"
	"testing"
	"time"

	"github.com/onsi/gomega"
)

func TestAsyncConvergence(t *testing.T) {
	g := gomega.NewWithT(t)
	ctx := t.Context()

	var processed atomic.Int32
	go func() {
		time.Sleep(30 * time.Millisecond)
		processed.Store(3)
	}()

	// Poll until processed reaches 3 and holds for 2 consecutive checks
	g.Eventually(func(inner gomega.Gomega, _ context.Context) {
		inner.Expect(processed.Load()).To(gomega.BeNumerically("==", 3))
	}).WithContext(ctx).
		WithTimeout(500 * time.Millisecond).
		WithPolling(10 * time.Millisecond).
		MustPassRepeatedly(2).
		Should(gomega.Succeed())

	// Verify the counter stays at 3 for 50ms
	g.Consistently(func() int32 {
		return processed.Load()
	}).WithContext(ctx).
		WithTimeout(50 * time.Millisecond).
		WithPolling(10 * time.Millisecond).
		Should(gomega.Equal(int32(3)))
}
```

---

### 5. End-to-End Pattern: Table-Driven `go test` with GoMock and Gomega

Combine `t.Run` + `t.Parallel()` with a per-subtest `gomock.NewController(t)` and `gomega.NewWithT(t)` to keep test cases isolated, expressive, and race-free.

- **Per-Subtest Wiring**: Instantiate `ctrl := gomock.NewController(t)` and `g := gomega.NewWithT(t)` _inside_ `t.Run` so every table row gets isolated mocks, automatic `ctrl.Finish()` cleanup, and independent failure reporting.
- **Define Small Consumer Interfaces**: Define the mocked interface in the package that _consumes_ the dependency (1–3 methods) rather than mocking massive concrete structs.
- **Common Gotchas**:
  - **Calling Outer `g.Expect` Inside `Eventually`**: Fails the test immediately on the first poll instead of retrying; always use the `g Gomega` argument passed into the closure.
  - **Sharing a `Controller` Across Parallel Subtests**: Causes flaky expectation collisions and data races under `go test -race`; create one controller per subtest.
  - **Forgetting `-typed` in `mockgen`**: Leaves `.Return(...)` accepting `...any`, allowing silent signature drift that panics only at test runtime.
  - **Asserting Exact Call Order Unnecessarily**: Reserve `gomock.InOrder` for workflows where sequence is part of the contract (e.g., charge before emit, lock before unlock); otherwise tests become brittle on harmless refactors.

```go
package checkout_test

import (
	"context"
	"errors"
	"fmt"
	"testing"

	"github.com/onsi/gomega"
	"go.uber.org/mock/gomock"
)

// --- Production code (typically in checkout.go) ---

var ErrInvalidAmount = errors.New("amount must be positive")

type ChargeInput struct {
	OrderID     string
	AmountCents int64
}

//go:generate go tool mockgen -typed -source=checkout.go -destination=mock_deps_test.go -package=checkout_test

type PaymentClient interface {
	Charge(ctx context.Context, in ChargeInput) (string, error)
}

type EventPublisher interface {
	PublishPaid(ctx context.Context, orderID, receiptID string) error
}

type CheckoutResult struct {
	OrderID   string
	ReceiptID string
}

type CheckoutService struct {
	payments PaymentClient
	events   EventPublisher
}

func (s *CheckoutService) Pay(ctx context.Context, orderID string, amount int64) (CheckoutResult, error) {
	if amount <= 0 {
		return CheckoutResult{}, ErrInvalidAmount
	}
	rcpt, err := s.payments.Charge(ctx, ChargeInput{OrderID: orderID, AmountCents: amount})
	if err != nil {
		return CheckoutResult{}, fmt.Errorf("charge gateway: %w", err)
	}
	if err := s.events.PublishPaid(ctx, orderID, rcpt); err != nil {
		return CheckoutResult{}, fmt.Errorf("publish event: %w", err)
	}
	return CheckoutResult{OrderID: orderID, ReceiptID: rcpt}, nil
}

// --- Table-driven unit test combining go test + GoMock + Gomega ---

func TestCheckoutService_Pay(t *testing.T) {
	t.Parallel()

	errGatewayTimeout := errors.New("gateway timeout")
	errBrokerDown := errors.New("broker unavailable")

	cases := []struct {
		name      string
		orderID   string
		amount    int64
		setupMock func(p *MockPaymentClient, e *MockEventPublisher)
		wantRes   CheckoutResult
		wantErr   error
	}{
		{
			name:    "rejects non-positive amount without calling dependencies",
			orderID: "ord-1",
			amount:  0,
			setupMock: func(p *MockPaymentClient, e *MockEventPublisher) {
				// No expectations registered: any call to p or e fails the test.
			},
			wantErr: ErrInvalidAmount,
		},
		{
			name:    "charges gateway then publishes event in order",
			orderID: "ord-2",
			amount:  4999,
			setupMock: func(p *MockPaymentClient, e *MockEventPublisher) {
				gomock.InOrder(
					p.EXPECT().
						Charge(gomock.Any(), gomock.Cond(func(in ChargeInput) bool {
							return in.OrderID == "ord-2" && in.AmountCents == 4999
						})).
						Return("rcpt-900", nil).
						Times(1),
					e.EXPECT().
						PublishPaid(gomock.Any(), "ord-2", "rcpt-900").
						Return(nil).
						Times(1),
				)
			},
			wantRes: CheckoutResult{OrderID: "ord-2", ReceiptID: "rcpt-900"},
		},
		{
			name:    "wraps payment failure and skips event publishing",
			orderID: "ord-3",
			amount:  1500,
			setupMock: func(p *MockPaymentClient, e *MockEventPublisher) {
				p.EXPECT().
					Charge(gomock.Any(), ChargeInput{OrderID: "ord-3", AmountCents: 1500}).
					Return("", errGatewayTimeout).
					Times(1)
				e.EXPECT().PublishPaid(gomock.Any(), gomock.Any(), gomock.Any()).Times(0)
			},
			wantErr: errGatewayTimeout,
		},
		{
			name:    "propagates publisher failure after charge succeeds",
			orderID: "ord-4",
			amount:  2000,
			setupMock: func(p *MockPaymentClient, e *MockEventPublisher) {
				p.EXPECT().
					Charge(gomock.Any(), ChargeInput{OrderID: "ord-4", AmountCents: 2000}).
					Return("rcpt-901", nil)
				e.EXPECT().
					PublishPaid(gomock.Any(), "ord-4", "rcpt-901").
					Return(errBrokerDown)
			},
			wantErr: errBrokerDown,
		},
	}

	for _, tc := range cases {
		t.Run(tc.name, func(t *testing.T) {
			t.Parallel()

			g := gomega.NewWithT(t)
			ctrl := gomock.NewController(t) // Auto-verifies expectations via t.Cleanup

			mockPayments := NewMockPaymentClient(ctrl)
			mockEvents := NewMockEventPublisher(ctrl)
			tc.setupMock(mockPayments, mockEvents)

			svc := &CheckoutService{
				payments: mockPayments,
				events:   mockEvents,
			}

			res, err := svc.Pay(t.Context(), tc.orderID, tc.amount)

			if tc.wantErr != nil {
				g.Expect(err).To(gomega.MatchError(tc.wantErr))
				g.Expect(res).To(gomega.BeZero())
				return
			}

			g.Expect(err).To(gomega.Succeed())
			g.Expect(res).To(gomega.Equal(tc.wantRes))
		})
	}
}
```
