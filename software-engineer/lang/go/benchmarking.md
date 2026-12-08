# Go Benchmarking: `testing.B` and `benchstat`

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 8, 2026                |
| Last Updated  | Dec 8, 2026                |

## References

- [Go `testing` Package Documentation](https://pkg.go.dev/testing): Official reference for `testing.B`, `b.Loop`, `b.RunParallel`, `testing.AllocsPerRun`, and benchmark flags
- [Go Blog — More Predictable Benchmarking with `testing.B.Loop`](https://go.dev/blog/testing-b-loop): Design rationale and compiler guarantees behind `for b.Loop()` (Go 1.24+)
- [Go `benchstat` Documentation](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat): Statistical A/B comparison CLI for Go benchmark outputs
- [profiling.md](./profiling.md): Capturing and analyzing CPU, heap, goroutine, block, and mutex profiles with `pprof`
- [testing.md](./testing.md): Unit testing with `go test`, GoMock (`v0.6.0`), and Gomega (`v1.44.0`)
- [networking_cli_and_system.md](./networking_cli_and_system.md): Quick overview of `go test` and basic `testing.B` usage
- [concurrency.md](./concurrency.md): Goroutines and `sync` primitives stressed by `b.RunParallel`
- [fundamentals.md](./fundamentals.md): Slices, maps, and memory behavior affecting `B/op` and `allocs/op`

## Description

Go's built-in `testing.B` harness measures execution latency (`ns/op`), throughput (`MB/s`), and heap allocations (`B/op`, `allocs/op`) directly through `go test`. Paired with `golang.org/x/perf/cmd/benchstat` for statistically rigorous A/B comparisons, it provides a reproducible baseline before and after performance optimizations.

## Concepts

### 1. Writing Built-In Benchmarks with `testing.B` and `b.Loop()`

Benchmark functions live in `*_test.go` files with signature `func BenchmarkXxx(b *testing.B)` and measure wall-clock time, throughput, and heap allocations per operation.

#### a. `for b.Loop()` (Go 1.24+) vs. Legacy `for range b.N`

Prefer `for b.Loop()` for all new benchmarks; it replaces the error-prone `for i := 0; i < b.N; i++` pattern.

| Behavior                   | `for b.Loop()` (Go 1.24+)                                                    | Legacy `for i := 0; i < b.N; i++`                                                    |
| :------------------------- | :--------------------------------------------------------------------------- | :----------------------------------------------------------------------------------- |
| **Outer Function Calls**   | Executes the benchmark function **once** per `-count` run                    | Re-invokes the entire benchmark function repeatedly while scaling `b.N`              |
| **Setup & Cleanup Timing** | Code before and after `for b.Loop()` is automatically excluded from timing   | Requires manual `b.ResetTimer()` after setup and `b.StopTimer()` before cleanup      |
| **Dead-Code Elimination**  | Compiler preserves function calls, parameters, and return values in the loop | Requires package-level sink variable (`var sink T`) to prevent optimizing calls away |
| **Per-Iteration Setup**    | Still requires `b.StopTimer()` / `b.StartTimer()` (avoid for nanosecond ops) | Same (`StopTimer` / `StartTimer` adds overhead on very fast operations)              |

#### b. Sub-Benchmarks, Memory/Throughput Reporting, and Parallelism

- **Allocations (`b.ReportAllocs()`)**: Records `B/op` and `allocs/op` for that benchmark even when `-benchmem` is not passed on the CLI.
- **Throughput (`b.SetBytes(n)`)**: Sets bytes processed per operation so `go test` prints `MB/s`.
- **Custom Metrics (`b.ReportMetric(val, unit)`)**: Appends domain metrics to the benchmark line (e.g., `b.ReportMetric(hitRate, "%-hit")`, or `ns/item`); pass `0` for `ns/op` to suppress the default metric if desired.
- **Sub-Benchmarks (`b.Run`)**: Parameterize benchmarks across input sizes or implementations (e.g., `impl=direct/tags=16`) in `key=value` naming style so `benchstat` can group by dimension.
- **Parallel Contention (`b.RunParallel`)**: Spawns `p * GOMAXPROCS` goroutines (set `p` via `b.SetParallelism(p)`, default `p = 1`) looping on `for pb.Next() { ... }` to stress locks, caches, and `sync.Pool` under concurrent load.
- **Zero-Allocation Regression Tests (`testing.AllocsPerRun`)**: Runs a function `runs` times sequentially inside a normal `TestXxx` and returns average heap allocations per call—useful for CI checks when hot paths must stay at `0` allocations (cannot be called inside parallel tests).

```go
package encode_test

import (
	"bytes"
	"encoding/json"
	"fmt"
	"sync"
	"testing"
)

type Event struct {
	ID      int64    `json:"id"`
	Service string   `json:"service"`
	Tags    []string `json:"tags"`
}

var bufPool = sync.Pool{
	New: func() any { return new(bytes.Buffer) },
}

func encodeDirect(e Event) ([]byte, error) {
	return json.Marshal(e)
}

func encodePooled(e Event) (int, error) {
	buf := bufPool.Get().(*bytes.Buffer)
	buf.Reset()
	defer bufPool.Put(buf)

	if err := json.NewEncoder(buf).Encode(e); err != nil {
		return 0, err
	}
	return buf.Len(), nil
}

func BenchmarkEncode(b *testing.B) {
	sizes := []int{2, 16, 128}

	for _, n := range sizes {
		tags := make([]string, n)
		for i := range tags {
			tags[i] = fmt.Sprintf("tag-%03d", i)
		}
		ev := Event{ID: 42, Service: "billing", Tags: tags}
		raw, _ := json.Marshal(ev)

		b.Run(fmt.Sprintf("impl=direct/tags=%d", n), func(b *testing.B) {
			b.ReportAllocs()
			b.SetBytes(int64(len(raw)))

			for b.Loop() {
				_, _ = encodeDirect(ev)
			}
		})

		b.Run(fmt.Sprintf("impl=pooled/tags=%d", n), func(b *testing.B) {
			b.ReportAllocs()
			b.SetBytes(int64(len(raw)))

			for b.Loop() {
				_, _ = encodePooled(ev)
			}
		})
	}
}

func BenchmarkEncodePooledParallel(b *testing.B) {
	ev := Event{ID: 42, Service: "billing", Tags: []string{"prod", "us-east"}}
	b.ReportAllocs()

	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			_, _ = encodePooled(ev)
		}
	})
}
```

---

### 2. Running Benchmarks with `go test`

Always skip unit tests with `-run=^$` when running benchmarks so test setup/runtime does not waste time or distort output, and capture multiple samples with `-count` to smooth out OS and CPU frequency noise.

| Flag                 | Default      | Purpose                                                                                         |
| :------------------- | :----------- | :---------------------------------------------------------------------------------------------- |
| `-bench <regex>`     | none         | Runs benchmarks matching `<regex>` (use `-bench=.` in POSIX shells, `-bench="."` in PowerShell) |
| `-run=^$`            | `.*`         | Skips all unit tests so only benchmarks execute (matching zero test names)                      |
| `-benchmem`          | `false`      | Reports `B/op` (heap bytes per op) and `allocs/op` (heap allocations per op)                    |
| `-benchtime <d\|Nx>` | `1s`         | Minimum duration per benchmark (e.g., `3s`) or exact iteration count (e.g., `500x`)             |
| `-count <n>`         | `1`          | Repeats each benchmark `n` times (use `10`+ for `benchstat` statistical significance)           |
| `-cpu <list>`        | `GOMAXPROCS` | Runs benchmarks at each listed `GOMAXPROCS` value (e.g., `-cpu=1,2,4,8`)                        |

```text
BenchmarkEncode/impl=direct/tags=16-8     512040    2310 ns/op   105.62 MB/s    544 B/op    5 allocs/op
BenchmarkEncode/impl=pooled/tags=16-8     689120    1745 ns/op   139.83 MB/s     64 B/op    1 allocs/op
                                   ^        ^         ^              ^            ^           ^
                              GOMAXPROCS  iters   latency       throughput    bytes/op    allocs/op
```

> [!TIP]
> To diagnose _why_ a benchmark is slow or allocating heavily, attach `-cpuprofile`, `-memprofile`, `-blockprofile`, `-mutexprofile`, or `-trace` to the same `go test -run=^$ -bench=...` invocation—see [profiling.md](./profiling.md).

---

### 3. Statistically Valid A/B Comparisons with `benchstat`

`golang.org/x/perf/cmd/benchstat` aggregates repeated benchmark runs into medians with confidence intervals and tests whether before/after differences are statistically significant (default: Mann-Whitney U-test at $\alpha = 0.05$).

| `benchstat` Flag      | Default | Purpose                                                                                                               |
| :-------------------- | :------ | :-------------------------------------------------------------------------------------------------------------------- |
| `-alpha <float>`      | `0.05`  | Significance threshold ($p < \alpha$ reports a percentage delta; otherwise `~`)                                       |
| `-confidence <float>` | `0.95`  | Confidence level for the reported `± %` interval                                                                      |
| `-delta-test <name>`  | `utest` | Statistical test: `utest` (Mann-Whitney U), `ttest` (Student's t), or `none`                                          |
| `-col <projection>`   | `.file` | Groups columns by file or benchmark sub-keys (e.g., `-col /impl` compares `impl=direct` vs `impl=pooled` in one file) |
| `-filter <query>`     | `*`     | Filters benchmarks by name or key-value attributes (e.g., `-filter ".name:Encode"`)                                   |
| `-format <fmt>`       | `text`  | Output format: `text`, `csv`, or `html`                                                                               |

```shell
# 1. Capture baseline (10 samples per benchmark, unit tests skipped)
go test -run=^$ -bench=BenchmarkEncode -benchmem -count=10 ./... | tee old.txt

# 2. Apply optimization, then capture candidate results
go test -run=^$ -bench=BenchmarkEncode -benchmem -count=10 ./... | tee new.txt

# 3. Compare statistically (no global install needed with go run)
go run golang.org/x/perf/cmd/benchstat@latest old.txt new.txt

# Bonus: compare sub-benchmark keys inside a single run (impl=direct vs impl=pooled)
go run golang.org/x/perf/cmd/benchstat@latest -col /impl old.txt
```

```text
# Example benchstat output:
# - "-24.46% (p=0.000 n=10)" means a statistically significant speedup.
# - "~ (p=0.481 n=10)" means no statistically significant difference at alpha=0.05.
goos: linux
goarch: amd64
pkg: example.com/encode
                 │   old.txt    │               new.txt               │
                 │    sec/op    │    sec/op     vs base               │
Encode/tags=16-8   2.310µ ± 2%    1.745µ ± 1%   -24.46% (p=0.000 n=10)
Encode/tags=128-8  14.82µ ± 3%    14.69µ ± 2%        ~ (p=0.481 n=10)
```

---

### 4. Common Benchmarking Pitfalls

- **Forgetting `-run=^$`**: Running `go test -bench=.` executes all unit tests first, adding unrelated runtime work before benchmarks start.
- **Dead-Code Elimination in Legacy `b.N` Loops**: Without `for b.Loop()`, the compiler can inline and discard pure function calls whose return values are ignored; either upgrade to `for b.Loop()` (Go 1.24+) or assign results to a package-level sink variable.
- **Resetting Timers Incorrectly**: Calling `b.ResetTimer()` inside the timed loop wipes measurements on every iteration; calling `b.StopTimer()` / `b.StartTimer()` inside a sub-microsecond loop skews results with timer overhead.
- **Comparing Single Runs Without `benchstat`**: Thermal throttling, turbo boost, and background processes routinely swing single-run numbers by 5–15%; always capture `-count=10` and check the `p`-value in `benchstat`.
- **Unrealistic Inputs or Warm Caches**: Microbenchmarking a single tiny constant input fits entirely in L1 cache and masks real-world branch mispredictions, hash collisions, or slice growth—parameterize realistic sizes via `b.Run`.
