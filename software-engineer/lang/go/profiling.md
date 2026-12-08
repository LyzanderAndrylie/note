# Go Profiling: `pprof`, `go tool trace`, and PGO

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 8, 2026                |
| Last Updated  | Dec 8, 2026                |

## References

- [Go `runtime/pprof` Package Documentation](https://pkg.go.dev/runtime/pprof): Programmatic CPU, heap, goroutine, block, mutex profiling, and profiler labels
- [Go `net/http/pprof` Package Documentation](https://pkg.go.dev/net/http/pprof): Live HTTP profiling endpoints for running services
- [Go `go tool trace` Documentation](https://pkg.go.dev/cmd/trace): Execution tracer for scheduler latency, GC pauses, and goroutine lifecycles
- [Go Profile-Guided Optimization (PGO) Guide](https://go.dev/doc/pgo): Feeding production CPU `pprof` profiles into `go build` via `default.pgo`
- [benchmarking.md](./benchmarking.md): Built-in `testing.B` microbenchmarks (`b.Loop`) and statistical comparison with `benchstat`
- [testing.md](./testing.md): Unit testing with `go test`, GoMock (`v0.6.0`), and Gomega (`v1.44.0`)
- [networking_cli_and_system.md](./networking_cli_and_system.md): Core `net/http` server routing and dedicated `ServeMux` setup
- [concurrency.md](./concurrency.md): Goroutines, channels, and `sync` primitives analyzed by block, mutex, and goroutine profiles

## Description

Go's profiling stack (`runtime/pprof`, `net/http/pprof`, `go tool pprof`, and `go tool trace`) pinpoints where CPU cycles, heap allocations, goroutines, and lock waits occur in both microbenchmarks and live production services. Captured CPU profiles can also feed back into the compiler via Profile-Guided Optimization (PGO) for automatic inlining and devirtualization wins.

## Concepts

### 1. Built-In Profile Types

Go collects sampling profiles at low runtime overhead, with several specialized profiles enabled on demand.

| Profile Type        | Mechanism / Sampling                                                      | Default State                                                | Primary Use Case                                                                                               |
| :------------------ | :------------------------------------------------------------------------ | :----------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------- |
| **CPU (`profile`)** | OS timer (`SIGPROF`) sampling active on-CPU stacks at ~100 Hz             | Opt-in per capture                                           | Finding hot loops, serialization overhead, regex/hash/reflection bottlenecks                                   |
| **Heap / Allocs**   | Samples heap allocations every ~512 KiB (`runtime.MemProfileRate`)        | Always on (low overhead)                                     | `inuse_space`/`inuse_objects` for leaks; `alloc_space`/`alloc_objects` for GC pressure                         |
| **Goroutine**       | Snapshot of all live goroutine stacks                                     | Always on                                                    | Diagnosing goroutine buildup, deadlocks, and blocked workers                                                   |
| **Goroutine Leak**  | GC reachability check for permanently unreachable blocked goroutines      | Experimental (`GOEXPERIMENT=goroutineleakprofile`, Go 1.26+) | Automatically isolating leaked goroutines stuck on unreachable channels/mutexes (`/debug/pprof/goroutineleak`) |
| **Block**           | Records time goroutines spend blocked on channels, `sync`, `select`       | **Off** (`0`)                                                | Enable with `runtime.SetBlockProfileRate(n)` (nanoseconds) or `-blockprofile`                                  |
| **Mutex**           | Records contention delay on `sync.Mutex` / `sync.RWMutex`                 | **Off** (`0`)                                                | Enable with `runtime.SetMutexProfileFraction(n)` (1 in `n` events) or `-mutexprofile`                          |
| **Execution Trace** | Event stream of scheduler, GC, syscalls, network poller (`go tool trace`) | Opt-in per capture                                           | Analyzing tail latency, STW GC pauses, and goroutine scheduling gaps                                           |

---

### 2. Capturing Profiles

Profiles can be collected in three contexts: offline during `go test` benchmarks, programmatically inside CLI/batch code (`runtime/pprof`), or live from running servers (`net/http/pprof`).

#### a. From `go test` Benchmarks

Run **one benchmark at a time** with `-run=^$` (skipping unit tests) and increase `-benchtime` (e.g., `5s`) so the 100 Hz CPU profiler collects 500+ stack samples instead of ~100.

```shell
# CPU + heap profile for a single benchmark
go test -run=^$ -bench=^BenchmarkEncode/impl=direct/tags=128$ \
  -benchtime=5s \
  -cpuprofile=cpu.out \
  -memprofile=mem.out \
  ./...

# Exact (100% unsampled) allocation profile — slower, ideal for microbenchmarks
go test -run=^$ -bench=^BenchmarkEncode$ -memprofile=mem_exact.out -memprofilerate=1 ./...

# Concurrency contention & scheduler trace for parallel benchmarks
go test -run=^$ -bench=^BenchmarkEncodePooledParallel$ \
  -benchtime=5s \
  -blockprofile=block.out \
  -mutexprofile=mutex.out \
  -trace=trace.out \
  ./...
```

#### b. Programmatic Profiling (`runtime/pprof`) and Profiler Labels

For CLI tools, batch jobs, or targeted code paths without an HTTP server, write profiles directly via `runtime/pprof`. Use `pprof.Do` + `pprof.Labels` to tag CPU samples and spawned goroutines by tenant, route, or pipeline stage (Go 1.27+ also surfaces `pprof.Do` labels in stack tracebacks).

```go
package main

import (
	"context"
	"fmt"
	"os"
	"runtime"
	"runtime/pprof"
)

func runWorkload(ctx context.Context, tenant string) {
	// Tag all CPU samples and goroutines spawned inside this block
	pprof.Do(ctx, pprof.Labels("tenant", tenant, "stage", "ingest"), func(labeledCtx context.Context) {
		sum := 0
		for i := range 10_000_000 {
			sum += i
		}
		fmt.Println("tenant:", tenant, "sum:", sum)
	})
}

func main() {
	// 1. CPU profile
	cpuFile, err := os.Create("cpu.out")
	if err != nil {
		panic(err)
	}
	defer cpuFile.Close()

	if err := pprof.StartCPUProfile(cpuFile); err != nil {
		panic(err)
	}
	defer pprof.StopCPUProfile()

	runWorkload(context.Background(), "acme")

	// 2. Heap snapshot (run runtime.GC() first for accurate live inuse_space)
	memFile, err := os.Create("mem.out")
	if err != nil {
		panic(err)
	}
	defer memFile.Close()

	runtime.GC()
	if err := pprof.WriteHeapProfile(memFile); err != nil {
		panic(err)
	}
}
```

#### c. Live HTTP Profiling (`net/http/pprof`)

Importing `_ "net/http/pprof"` registers handlers on `http.DefaultServeMux`. In production services, register the handlers explicitly on a **dedicated `http.ServeMux`** bound to loopback (`127.0.0.1`) or an internal admin network interface so profiling endpoints are never exposed publicly.

> [!CAUTION]
> Never expose `/debug/pprof/` on a public HTTP server—profiles leak internal memory contents, function names, and query parameters, and attackers can trigger expensive CPU/GC spikes via `?seconds=...` or `?gc=1`.

| Endpoint                          | Description                                                                   |
| :-------------------------------- | :---------------------------------------------------------------------------- |
| `/debug/pprof/`                   | HTML index listing live profile counts and links                              |
| `/debug/pprof/profile?seconds=30` | Captures a 30-second CPU profile (default `30s`)                              |
| `/debug/pprof/heap`               | Live heap snapshot (append `?gc=1` to force GC before sampling `inuse_space`) |
| `/debug/pprof/allocs`             | Cumulative allocation profile since process start                             |
| `/debug/pprof/goroutine?debug=2`  | Full human-readable goroutine stack dump (`debug=0` returns binary `pprof`)   |
| `/debug/pprof/block` / `/mutex`   | Blocking and mutex profiles (require enabling runtime sampling rates first)   |
| `/debug/pprof/trace?seconds=5`    | 5-second execution trace inspectable via `go tool trace`                      |

```go
package main

import (
	"log"
	"net/http"
	"net/http/pprof"
	"runtime"
)

func startAdminProfiler() {
	// Opt in to low-overhead block/mutex sampling (0 disables)
	runtime.SetBlockProfileRate(10_000)  // sample blocking events >= 10µs
	runtime.SetMutexProfileFraction(100) // sample ~1% of mutex contention events

	mux := http.NewServeMux()
	mux.HandleFunc("GET /debug/pprof/", pprof.Index)
	mux.HandleFunc("GET /debug/pprof/cmdline", pprof.Cmdline)
	mux.HandleFunc("GET /debug/pprof/profile", pprof.Profile)
	mux.HandleFunc("GET /debug/pprof/symbol", pprof.Symbol)
	mux.HandleFunc("GET /debug/pprof/trace", pprof.Trace)

	// Bind strictly to loopback (or an internal admin VPC interface)
	go func() {
		log.Println("pprof listening on http://127.0.0.1:6060/debug/pprof/")
		if err := http.ListenAndServe("127.0.0.1:6060", mux); err != nil {
			log.Printf("pprof server stopped: %v", err)
		}
	}()
}
```

---

### 3. Analyzing Profiles with `go tool pprof` and `go tool trace`

Treat profiling as an iterative feedback loop: profile the single biggest bottleneck, make one targeted change, and verify with `-diff_base` (and `benchstat` for benchmarks—see [benchmarking.md](./benchmarking.md)).

```mermaid
flowchart LR
    Capture["1. Capture Profile (CPU / Heap / Mutex)"] --> Inspect["2. Inspect Flame Graph & list Hot Lines"]
    Inspect --> Optimize["3. Apply Targeted Optimization"]
    Optimize --> Diff["4. Verify with pprof -diff_base & benchstat"]
    Diff -- "Still above budget" --> Capture
    Diff -- "Target met" --> Done["Ship & Optional PGO (default.pgo)"]
```

- **Web UI (`-http=:0`)**: Opens a local browser UI on an ephemeral port with Flame Graph (default view in Go 1.26+), Call Graph (requires Graphviz `dot`), Top table, Peek, and Source views.
- **Understanding `flat` vs. `cum`**:
  - **`flat` (`flat%`)**: CPU time or allocations spent directly inside the function itself (excluding callees). High `flat` points to an expensive tight loop or direct allocation.
  - **`cum` (`cum%`)**: Cumulative cost of the function **plus everything it calls**. Sort by `top -cum` to find high-level callers responsible for an entire expensive subtree (e.g., an HTTP handler triggering repeated JSON reflection).
- **Memory Sample Indices**:
  - `-alloc_space` / `-alloc_objects`: Total bytes/objects allocated over the run (including garbage-collected objects)—use this to reduce **GC CPU overhead and tail latency**.
  - `-inuse_space` / `-inuse_objects`: Live bytes/objects retained at snapshot time—use this to hunt **memory leaks and high RSS**.
- **Differential Profiling (`-diff_base`)**: Subtracts a baseline profile from a candidate profile (`go tool pprof -http=:0 -diff_base=old_cpu.out new_cpu.out`); green nodes shrank, red nodes regressed.

| Command / Flag                                                        | Context     | Effect                                                                  |
| :-------------------------------------------------------------------- | :---------- | :---------------------------------------------------------------------- |
| `go tool pprof -http=:0 cpu.out`                                      | CLI         | Launches interactive web UI (Flame Graph, Graph, Top, Source)           |
| `go tool pprof -top -cum cpu.out`                                     | CLI         | Prints top functions sorted by cumulative cost directly to stdout       |
| `go tool pprof -alloc_space mem.out`                                  | CLI         | Inspects total allocated bytes instead of default `inuse_space`         |
| `go tool pprof -diff_base=a.out b.out`                                | CLI         | Computes delta between baseline (`a.out`) and candidate (`b.out`)       |
| `go tool pprof -seconds=30 http://127.0.0.1:6060/debug/pprof/profile` | CLI         | Fetches and analyzes a live 30s CPU profile over HTTP                   |
| `go tool pprof -tagroot=tenant cpu.out`                               | CLI         | Groups flame graph roots by `pprof.Labels` key (`tenant`)               |
| `go tool trace trace.out`                                             | CLI         | Opens the scheduler/GC/goroutine timeline viewer in a browser           |
| `top [N]` / `top -cum`                                                | Interactive | Lists top `N` functions by `flat` or `cum` weight                       |
| `list <regex>`                                                        | Interactive | Annotates matching Go source lines with per-line `flat` and `cum` costs |
| `peek <regex>`                                                        | Interactive | Shows direct callers and callees of matching functions                  |
| `focus=<regex>` / `ignore=<regex>`                                    | Interactive | Filters callstacks to only those containing / excluding `<regex>`       |

```shell
# 1. Inspect CPU hot lines non-interactively
go tool pprof -top -cum -nodecount=15 cpu.out
go tool pprof -list='encodeDirect|encodePooled' cpu.out

# 2. Inspect allocation hotspots (bytes and object counts)
go tool pprof -top -alloc_space mem.out
go tool pprof -top -alloc_objects mem.out

# 3. Open visual Flame Graph diff comparing before vs. after optimization
go tool pprof -http=:0 -diff_base=cpu_old.out cpu_new.out
```

---

### 4. Profile-Guided Optimization (PGO)

Feed a representative production CPU `pprof` profile back into the Go compiler so it applies smarter function inlining and interface devirtualization (commonly delivering 2–14% CPU reduction with zero code changes).

- **Automatic Discovery**: Save a merged/representative production CPU profile as `default.pgo` inside your `main` package directory—`go build` enables `-pgo=auto` automatically.
- **Explicit Path**: Pass `go build -pgo=/path/to/prod.pgo ./...` in CI pipelines (or `-pgo=off` to disable).
- **Merging Multi-Instance Profiles**: Combine CPU profiles from several production replicas using `go tool pprof -proto prod1.pgo prod2.pgo > default.pgo` before committing or building.

---

### 5. Common Profiling Pitfalls

- **Too Short `-benchtime` When Profiling Benchmarks**: At ~100 Hz CPU sampling, a `1s` benchmark yields only ~100 stack samples—too sparse for reliable line-level attribution; use `-benchtime=5s` or `10s` when capturing `cpu.out`.
- **Mixing Unit Tests or Multiple Benchmarks in One Profile**: Forgetting `-run=^$` or running `-bench=.` mixes unrelated code paths into the same profile; target a single benchmark regex.
- **Confusing `inuse_space` with `alloc_space`**: `go tool pprof mem.out` defaults to `inuse_space`, which misses short-lived allocations already swept by GC; always check `-alloc_space` and `-alloc_objects` when optimizing throughput or GC pauses.
- **Zero-Sample Block/Mutex Profiles in Live Services**: Block and mutex profiles stay empty unless `runtime.SetBlockProfileRate` and `runtime.SetMutexProfileFraction` are configured to non-zero values at startup.
- **Exposing `net/http/pprof` on `http.DefaultServeMux`**: Using the blank import `_ "net/http/pprof"` attaches handlers to the global default mux; always serve `pprof` on a private loopback/admin listener instead.
