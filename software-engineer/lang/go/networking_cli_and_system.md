# Go Networking, CLI, Logging, Testing, and OS Processes

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [Go net/http Package Documentation](https://pkg.go.dev/net/http): HTTP client, `http.Handler`, `http.HandlerFunc`, and server routing
- [Go testing Package Documentation](https://pkg.go.dev/testing): Unit tests, subtests (`t.Run`), and `testing.B` benchmarks (`b.Loop`)
- [Go log/slog Package Documentation](https://pkg.go.dev/log/slog): Structured JSON and text logging handlers
- [concurrency.md](./concurrency.md): Goroutines, `sync.WaitGroup`, and `context.Context` cancellation
- [errors_and_control.md](./errors_and_control.md): `errors.AsType` and `defer` behavior (`os.Exit` caveat)
- [io_and_filesystem.md](./io_and_filesystem.md): `bufio` readers/scanners and `io` pipes
- [testing.md](./testing.md): Deep dive into `go test`, GoMock (`v0.6.0`), and Gomega (`v1.44.0`)
- [benchmarking.md](./benchmarking.md): Deep dive into `testing.B` (`b.Loop`) and `benchstat`
- [profiling.md](./profiling.md): Deep dive into `pprof`, `go tool trace`, and PGO

## Description

Go ships production-ready standard library packages for HTTP clients/servers, TCP/UDP sockets, CLI flag/subcommand parsing, structured logging, table-driven tests and benchmarks, and OS process/signal management. This guide summarizes each subsystem and its idiomatic patterns.

## Concepts

### 1. HTTP Clients, Servers, and the `HandlerFunc` Adapter

`net/http` builds servers around the single-method `http.Handler` interface (`ServeHTTP(ResponseWriter, *Request)`), using `http.HandlerFunc` to adapt ordinary functions without boilerplate structs.

- **HTTP Client (`http.Get`)**: Uses `http.DefaultClient`; always `defer resp.Body.Close()` after checking `err != nil`, then stream with `bufio.NewScanner(resp.Body)` or `io.ReadAll(resp.Body)`.
- **Why `http.HandlerFunc` Works**: Go lets you attach methods to function types (`type HandlerFunc func(ResponseWriter, *Request)` with `func (f HandlerFunc) ServeHTTP(w, r) { f(w, r) }`). `http.HandleFunc("/hello", hello)` wraps your handler function automatically and registers it on the default `ServeMux` (`nil` passed to `http.ListenAndServe`).

```go
package main

import (
	"fmt"
	"net/http"
)

func hello(w http.ResponseWriter, req *http.Request) {
	fmt.Fprintf(w, "hello\n")
}

func headers(w http.ResponseWriter, req *http.Request) {
	for name, vals := range req.Header {
		for _, v := range vals {
			fmt.Fprintf(w, "%v: %v\n", name, v)
		}
	}
}

func main() {
	http.HandleFunc("/hello", hello)
	http.HandleFunc("/headers", headers)
	// http.ListenAndServe(":8090", nil)
}
```

---

### 2. TCP and UDP Sockets

`net` exposes low-level stream sockets (`net.Listen`/`Accept`/`Dial` for TCP) and datagram sockets (`net.ListenUDP`/`ReadFromUDP`/`WriteToUDP` for UDP).

- **TCP Server Pattern**: Bind with `net.Listen("tcp", ":8090")`, `defer listener.Close()`, accept connections in a loop, and dispatch each `net.Conn` to `go handleConnection(conn)` (with `defer conn.Close()`) so the accept loop never blocks.
- **In-Process Client/Server Sync**: Signal readiness from the server goroutine via `close(serverReady)` (an unbuffered `chan struct{}`) before the client dials to prevent connection-refused races.
- **UDP Sockets**: Server binds `net.ListenUDP("udp", udpAddr)` and replies to the sender address returned by `ReadFromUDP(buf)` via `WriteToUDP(reply, clientAddr)`. A client using `net.Dial("udp", addr)` binds a local socket to a target remote address without a TCP-style handshake, allowing `conn.Write` / `conn.Read`.

#### a. TCP Client and Server

```go
package main

import (
	"bufio"
	"fmt"
	"net"
	"sync"
)

func main() {
	var wg sync.WaitGroup
	serverReady := make(chan struct{})

	// 1. Bind TCP listener on an ephemeral localhost port
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		fmt.Println("Listen error:", err)
		return
	}
	defer ln.Close()

	actualAddr := ln.Addr().String()
	wg.Add(2)

	// 2. TCP Server: accept one connection, read a line, and reply
	go func() {
		defer wg.Done()
		close(serverReady)

		conn, err := ln.Accept()
		if err != nil {
			fmt.Println("Server accept error:", err)
			return
		}
		defer conn.Close()

		msg, err := bufio.NewReader(conn).ReadString('\n')
		if err != nil {
			fmt.Println("Server read error:", err)
			return
		}
		fmt.Print("Server got: ", msg)

		if _, err := conn.Write([]byte("pong\n")); err != nil {
			fmt.Println("Server write error:", err)
			return
		}
	}()

	// 3. TCP Client: wait for listener, dial, send, and read reply
	go func() {
		defer wg.Done()
		<-serverReady

		conn, err := net.Dial("tcp", actualAddr)
		if err != nil {
			fmt.Println("Client dial error:", err)
			return
		}
		defer conn.Close()

		if _, err := conn.Write([]byte("ping\n")); err != nil {
			fmt.Println("Client write error:", err)
			return
		}

		reply, err := bufio.NewReader(conn).ReadString('\n')
		if err != nil {
			fmt.Println("Client read error:", err)
			return
		}
		fmt.Print("Client got: ", reply)
	}()

	wg.Wait()
}

// Output:
// Server got: ping
// Client got: pong
```

#### b. UDP Client and Server

```go
package main

import (
	"fmt"
	"net"
	"sync"
)

func main() {
	var wg sync.WaitGroup
	serverReady := make(chan struct{})

	// 1. Resolve and bind UDP socket on an ephemeral localhost port
	udpAddr, err := net.ResolveUDPAddr("udp", "127.0.0.1:0")
	if err != nil {
		fmt.Println("Resolve error:", err)
		return
	}

	srvConn, err := net.ListenUDP("udp", udpAddr)
	if err != nil {
		fmt.Println("ListenUDP error:", err)
		return
	}
	defer srvConn.Close()

	actualAddr := srvConn.LocalAddr().String()
	wg.Add(2)

	// 2. UDP Server: read datagram and reply to the sender's address
	go func() {
		defer wg.Done()
		close(serverReady)

		buf := make([]byte, 1024)
		n, clientAddr, err := srvConn.ReadFromUDP(buf)
		if err != nil {
			fmt.Println("Server read error:", err)
			return
		}
		fmt.Print("Server got: ", string(buf[:n]))

		if _, err := srvConn.WriteToUDP([]byte("pong\n"), clientAddr); err != nil {
			fmt.Println("Server write error:", err)
			return
		}
	}()

	// 3. UDP Client: bind remote target via Dial, send datagram, and read reply
	go func() {
		defer wg.Done()
		<-serverReady

		conn, err := net.Dial("udp", actualAddr)
		if err != nil {
			fmt.Println("Client dial error:", err)
			return
		}
		defer conn.Close()

		if _, err := conn.Write([]byte("ping\n")); err != nil {
			fmt.Println("Client write error:", err)
			return
		}

		buf := make([]byte, 1024)
		n, err := conn.Read(buf)
		if err != nil {
			fmt.Println("Client read error:", err)
			return
		}
		fmt.Print("Client got: ", string(buf[:n]))
	}()

	wg.Wait()
}

// Output:
// Server got: ping
// Client got: pong
```

---

### 3. CLI Arguments, Flags, Subcommands, and Environment Variables

Go parses raw arguments (`os.Args`), top-level flags (`flag`), git-style subcommands (`flag.NewFlagSet`), and environment variables (`os.Getenv`/`Setenv`/`Environ`) in the standard library.

- **Flags (`flag`)**: `flag.String`, `flag.Int`, and `flag.Bool` return pointers; call `flag.Parse()` before reading `*wordPtr` or trailing `flag.Args()`.
- **Subcommands (`flag.NewFlagSet`)**: Create an isolated `FlagSet` per subcommand (`fooCmd := flag.NewFlagSet("foo", flag.ExitOnError)`) and call `fooCmd.Parse(os.Args[2:])` after switching on `os.Args[1]`. Flags defined on `foo` are rejected when invoking `bar`.
- **Environment**: `os.Getenv("KEY")` returns `""` if unset; `os.Environ()` returns `"KEY=VAL"` strings.

```go
package main

import (
	"flag"
	"fmt"
	"os"
)

func main() {
	fooCmd := flag.NewFlagSet("foo", flag.ExitOnError)
	fooEnable := fooCmd.Bool("enable", false, "enable feature")

	args := []string{"app", "foo", "-enable", "a1"}
	switch args[1] {
	case "foo":
		fooCmd.Parse(args[2:])
		fmt.Println("enable:", *fooEnable, "tail:", fooCmd.Args())
	default:
		os.Exit(1)
	}
}

// Output:
// enable: true tail: [a1]
```

---

### 4. Standard and Structured Logging

Go pairs the lightweight `log` package (writing diagnostic output to `os.Stderr` by default) with `log/slog` for structured key-value and JSON logging.

- **`log`**: `log.Println` writes to `os.Stderr` (keeping stdout clean for program output); customize timestamps/call-sites via `log.SetFlags(log.LstdFlags | log.Lmicroseconds | log.Lshortfile)` or create custom loggers with `log.New(writer, prefix, flags)`.
- **`log/slog`**: `slog.New(slog.NewJSONHandler(os.Stderr, nil))` emits machine-parseable JSON records with arbitrary structured attributes (`myslog.Info("msg", "key", "val", "age", 25)`).

```go
package main

import (
	"bytes"
	"fmt"
	"log"
	"log/slog"
	"os"
)

func main() {
	var buf bytes.Buffer
	buflog := log.New(&buf, "buf:", log.LstdFlags)
	buflog.Println("hello")
	fmt.Print(buf.String())

	logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
	logger.Info("hi there", "key", "val", "age", 25)
}

// Output (timestamps vary):
// buf:2026/12/06 15:25:00 hello
// {"time":"2026-12-06T15:25:00+07:00","level":"INFO","msg":"hi there","key":"val","age":25}
```

---

### 5. Testing and Benchmarking

Test files end in `_test.go`, unit tests start with `TestXxx(t *testing.T)`, and benchmarks start with `BenchmarkXxx(b *testing.B)`.

- **Failures**: `t.Errorf(...)` marks failure and continues the test; `t.Fatalf(...)` aborts the current test immediately.
- **Table-Driven Subtests**: Slice of anonymous `{inputs, want}` structs paired with `t.Run(name, func(t *testing.T) { ... })` runs each row as an independently reportable subtest under `go test -v`.
- **Benchmarks (`for b.Loop()`, Go 1.24+)**: Place setup outside `for b.Loop() { ... }`; `b.Loop()` automatically calibrates iteration counts and prevents dead-code elimination. Run in PowerShell with quoted `go test -bench="."` (or `go test -bench=.` in POSIX shells).

```go
package main

import (
	"fmt"
	"testing"
)

func IntMin(a, b int) int {
	if a < b {
		return a
	}
	return b
}

func TestIntMinTableDriven(t *testing.T) {
	tests := []struct {
		a, b, want int
	}{
		{0, 1, 0},
		{2, -2, -2},
	}
	for _, tt := range tests {
		t.Run(fmt.Sprintf("%d,%d", tt.a, tt.b), func(t *testing.T) {
			if ans := IntMin(tt.a, tt.b); ans != tt.want {
				t.Errorf("got %d, want %d", ans, tt.want)
			}
		})
	}
}

func BenchmarkIntMin(b *testing.B) {
	for b.Loop() {
		IntMin(1, 2)
	}
}
```

---

### 6. Processes, Signals, and Exit Semantics

Go manages child commands via `os/exec`, replaces the current process via `syscall.Exec`, integrates OS signals into `context.Context`, and exits immediately with `os.Exit`.

- **Spawning Processes (`os/exec`)**:
  - `exec.Command("date").Output()` runs and captures stdout; inspect failures with `errors.AsType[*exec.Error]` (binary/exec failure) and `errors.AsType[*exec.ExitError]` (non-zero `ExitCode()`).
  - For streaming stdin/stdout, grab `StdinPipe()` and `StdoutPipe()`, call `cmd.Start()`, write and **close** `StdinPipe`, read stdout, then call `cmd.Wait()`.
  - Pass explicit argument slices (`exec.Command("ls", "-la")`), or invoke a shell explicitly (`exec.Command("bash", "-c", "...")`).
- **Replacing Process (`syscall.Exec`)**: Resolve absolute binary path with `exec.LookPath("ls")` and pass `args` (with program name at index 0) plus `os.Environ()`.
- **Signals (`signal.NotifyContext`)**: `ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM); defer stop()` blocks on `<-ctx.Done()` and explains the triggering signal via `context.Cause(ctx)`.
- **Exit (`os.Exit`)**: `main()` takes no return code; `os.Exit(3)` exits immediately with status `3` and **does not execute `defer` statements**.

```go
package main

import (
	"errors"
	"fmt"
	"io"
	"os/exec"
)

func main() {
	// 1. Stream stdin/stdout pipes with an external command
	grepCmd := exec.Command("grep", "hello")

	in, err := grepCmd.StdinPipe()
	if err != nil {
		fmt.Println("StdinPipe error:", err)
		return
	}

	out, err := grepCmd.StdoutPipe()
	if err != nil {
		fmt.Println("StdoutPipe error:", err)
		return
	}

	if err := grepCmd.Start(); err != nil {
		fmt.Println("Start error:", err)
		return
	}

	if _, err := in.Write([]byte("hello grep\ngoodbye grep")); err != nil {
		fmt.Println("Write error:", err)
		return
	}
	if err := in.Close(); err != nil {
		fmt.Println("Close error:", err)
		return
	}

	res, err := io.ReadAll(out)
	if err != nil {
		fmt.Println("ReadAll error:", err)
		return
	}
	if err := grepCmd.Wait(); err != nil {
		fmt.Println("Wait error:", err)
		return
	}
	fmt.Print(string(res))

	// 2. Inspect non-zero exit codes via errors.AsType
	if _, err := exec.Command("date", "-x").Output(); err != nil {
		if e, ok := errors.AsType[*exec.ExitError](err); ok {
			fmt.Println("exit code:", e.ExitCode())
		}
	}
}

// Output:
// hello grep
// exit code: 1
```
