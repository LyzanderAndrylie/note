# gRPC & Go Interceptors: Architecture, HTTP/2 Transport & Middleware Guide

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 7, 2026                |
| Last Updated  | Dec 7, 2026                |

## References

- [gRPC Core Concepts & Architecture](https://grpc.io/docs/what-is-grpc/core-concepts/): Service definitions, 4 RPC patterns, deadlines, channels, and metadata
- [gRPC over HTTP/2 Protocol Specification](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md): Exact HTTP/2 headers, 5-byte length-prefixed framing, and trailers
- [gRPC-Go (`google.golang.org/grpc`)](https://pkg.go.dev/google.golang.org/grpc): Official Go implementation, `grpc.NewClient`, interceptors, and `stats.Handler`
- [gRPC Status Codes](https://grpc.io/docs/guides/status-codes/): Canonical error codes and when to return each
- [protobuf.md](./protobuf.md): Companion guide to Protocol Buffers schema design, binary wire format, and the Buf toolchain
- [tls.md](../auth/tls.md): Transport encryption and mutual TLS (mTLS) authentication for gRPC channels
- [jwt.md](../auth/jwt.md): Bearer token verification commonly implemented inside gRPC auth interceptors
- [observability.md](./observability.md): OpenTelemetry tracing, metrics, and context propagation across RPC boundaries
- [backpressure.md](./backpressure.md): HTTP/2 flow control and streaming backpressure across producers and consumers
- [concurrency.md](../../lang/go/concurrency.md): Go `context.Context` cancellation, goroutines, and concurrency primitives
- [networking_cli_and_system.md](../../lang/go/networking_cli_and_system.md): Go `net/http`, TCP listeners, and graceful shutdown patterns

## Description

**gRPC** is a high-performance, contract-first **Remote Procedure Call (RPC)** framework built on **HTTP/2** and **Protocol Buffers** that supports multiplexed binary framing, bidirectional streaming, deadline propagation, and strongly typed generated clients/servers. **gRPC Interceptors** act as composable middleware around unary and streaming RPCs—enabling cross-cutting concerns such as authentication, structured logging, panic recovery, rate limiting, and metadata propagation without polluting business logic.

## Concepts

### 1. gRPC over HTTP/2: Framing, Headers & Trailers

Unlike REST over HTTP/1.1 (one request per connection at a time, text headers, JSON bodies), gRPC runs exclusively over **HTTP/2**, multiplexing hundreds of concurrent RPCs as independent **streams** over a single persistent TCP/TLS connection.

- **Why HTTP/2 Matters**:
  - **Multiplexing**: Eliminates HTTP/1.1 head-of-line blocking at the application layer; multiple concurrent RPCs share one TCP connection.
  - **HPACK Header Compression**: Compresses repeated headers (`authorization`, `user-agent`, `:authority`) into compact indexed references.
  - **Stream-Level & Connection-Level Flow Control**: Built-in `WINDOW_UPDATE` frames apply automatic backpressure to fast senders without stalling unrelated streams.
  - **Trailers**: HTTP/2 allows sending a final `HEADERS` frame (`END_STREAM`) _after_ all `DATA` frames—allowing a server to stream messages and still report an error (`grpc-status`) at the end.
- **5-Byte Length-Prefixed Message Frame**:
  - Every gRPC message inside HTTP/2 `DATA` frames is prefixed with **5 bytes**:
    - **Byte 0 (`Compressed-Flag`)**: `0` (uncompressed) or `1` (compressed with `grpc-encoding`, e.g., `gzip`).
    - **Bytes 1–4 (`Message-Length`)**: 32-bit unsigned big-endian integer specifying payload byte length.
    - **Bytes 5..N (`Message`)**: Serialized Protobuf bytes (default max receive message size in gRPC-Go is **4 MiB**; override with `grpc.MaxRecvMsgSize`).
- **Wire Mapping**:
  - **Request Headers**: `POST /<package>.<Service>/<Method>`, `content-type: application/grpc`, `te: trailers`, optional `grpc-timeout: 5S`, and custom metadata headers.
  - **Response Headers**: `:status: 200`, `content-type: application/grpc`, optional server metadata.
  - **Response Trailers**: `grpc-status: 0` (OK) or non-zero error code, `grpc-message` (percent-encoded description), and optional `grpc-status-details-bin` (rich structured error details).

#### Interaction

```mermaid
sequenceDiagram
    participant Client as gRPC Client
    participant Server as gRPC Server

    Client->>Server: HEADERS (POST /orders.v1.OrderService/GetOrder, content-type: application/grpc, grpc-timeout: 2S)
    Client->>Server: DATA (1B flag=0 + 4B len + Protobuf GetOrderRequest, END_STREAM)
    Server-->>Client: HEADERS (:status 200, content-type: application/grpc)
    Server-->>Client: DATA (1B flag=0 + 4B len + Protobuf GetOrderResponse)
    Server-->>Client: HEADERS/Trailers (grpc-status: 0, grpc-message: "", END_STREAM)
```

---

### 2. Service Definitions & The Four RPC Patterns

Every gRPC service is declared in a `.proto` file (see [protobuf.md](./protobuf.md)) and supports four communication patterns on top of HTTP/2 streams.

| Pattern                    | Protobuf Signature                                         | Typical Use Case                                            |
| :------------------------- | :--------------------------------------------------------- | :---------------------------------------------------------- |
| **Unary**                  | `rpc GetOrder(GetOrderReq) returns (GetOrderResp)`         | Standard request-response (CRUD, auth checks, lookups)      |
| **Server Streaming**       | `rpc WatchOrders(WatchReq) returns (stream OrderEvent)`    | Live feeds, tailing logs, paginated result sets, pub/sub    |
| **Client Streaming**       | `rpc UploadChunks(stream Chunk) returns (UploadSummary)`   | Large file uploads, batched telemetry ingestion             |
| **Bidirectional Streaming**| `rpc Chat(stream ChatMsg) returns (stream ChatMsg)`        | Real-time sync, collaborative editing, interactive sessions |

```protobuf
syntax = "proto3";

package orders.v1;

service OrderService {
  // 1. Unary RPC
  rpc GetOrder(GetOrderRequest) returns (GetOrderResponse);

  // 2. Server-streaming RPC
  rpc WatchOrders(WatchOrdersRequest) returns (stream OrderEvent);

  // 3. Client-streaming RPC
  rpc BatchCreateOrders(stream CreateOrderRequest) returns (BatchCreateOrdersResponse);

  // 4. Bidirectional-streaming RPC
  rpc SyncInventory(stream InventoryUpdate) returns (stream InventoryAck);
}

message GetOrderRequest {
  string id = 1;
}

message GetOrderResponse {
  string id = 1;
  string status = 2;
}

message WatchOrdersRequest {
  string customer_id = 1;
}

message OrderEvent {
  string order_id = 1;
  string event_type = 2;
}

message CreateOrderRequest {
  string customer_id = 1;
  int64 total_cents = 2;
}

message BatchCreateOrdersResponse {
  uint32 created_count = 1;
}

message InventoryUpdate {
  string sku = 1;
  int32 delta = 2;
}

message InventoryAck {
  string sku = 1;
  bool accepted = 2;
}
```

---

### 3. Metadata, Deadlines, Cancellation & Rich Error Handling

gRPC provides first-class primitives for propagating request context and structured errors across microservices.

- **Metadata (`google.golang.org/grpc/metadata`)**:
  - Key-value pairs sent as HTTP/2 headers/trailers (`metadata.MD` is `map[string][]string`).
  - Keys are **always lowercased** by gRPC. Binary values must use a `-bin` suffix (e.g., `trace-context-bin`) and are automatically Base64-encoded on the wire.
  - **Incoming vs. Outgoing Context**: On a server, read client headers with `metadata.FromIncomingContext(ctx)`. When making a downstream RPC, attach headers with `metadata.NewOutgoingContext(ctx, md)` or `metadata.AppendToOutgoingContext(ctx, "k", "v")`—incoming metadata is **not** automatically forwarded.
- **Deadlines & Cancellation**:
  - Always set a deadline on client calls via `context.WithTimeout(ctx, 2*time.Second)`.
  - gRPC translates the remaining time into the `grpc-timeout` HTTP/2 header, automatically propagating a tighter deadline to downstream services and cancelling in-flight work (`ctx.Done()`) if the caller disconnects or times out.
- **Canonical Status Codes & Rich Error Details**:
  - Return errors via `status.Error(codes.NotFound, "order not found")` or `status.Errorf(...)`. Returning a plain Go `error` maps to `codes.Unknown`.
  - Attach machine-readable structured details (`errdetails.BadRequest`, `errdetails.RetryInfo`, `errdetails.ErrorInfo`) via `st.WithDetails(...)` so clients can programmatically inspect field violations without regex-parsing error strings.

| gRPC Code            | Numeric | Equivalent HTTP | Retryable? | When to Use                                                        |
| :------------------- | :------ | :-------------- | :--------- | :----------------------------------------------------------------- |
| `OK`                 | `0`     | `200`           | N/A        | Success                                                            |
| `Cancelled`          | `1`     | `499`           | Conditional| Caller cancelled the RPC or closed the connection                  |
| `InvalidArgument`    | `3`     | `400`           | No         | Malformed client input (validation failure)                        |
| `DeadlineExceeded`   | `4`     | `504`           | Conditional| Deadline expired before RPC completed (check idempotency first)    |
| `NotFound`           | `5`     | `404`           | No         | Requested entity does not exist                                    |
| `AlreadyExists`      | `6`     | `409`           | No         | Entity creation conflicted with an existing record                 |
| `PermissionDenied`   | `7`     | `403`           | No         | Authenticated caller lacks permission for this operation           |
| `ResourceExhausted`  | `8`     | `429`           | Yes (backoff)| Rate limit or quota exceeded                                     |
| `FailedPrecondition` | `9`     | `400`           | No         | System state prevents the operation (e.g., refunding unpaid order) |
| `Internal`           | `13`    | `500`           | No         | Unexpected server invariant violation or panic                     |
| `Unavailable`        | `14`    | `503`           | Yes (backoff)| Transient network failure, server shutting down, overload        |
| `Unauthenticated`    | `16`    | `401`           | No         | Missing, expired, or invalid authentication credentials            |

```go
package errorsdemo

import (
	"google.golang.org/genproto/googleapis/rpc/errdetails"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/status"
)

// Returning a structured validation error from a server handler
func invalidOrderIDError(field, desc string) error {
	st := status.New(codes.InvalidArgument, "invalid request parameters")
	detailed, err := st.WithDetails(&errdetails.BadRequest{
		FieldViolations: []*errdetails.BadRequest_FieldViolation{
			{Field: field, Description: desc},
		},
	})
	if err != nil {
		return st.Err()
	}
	return detailed.Err()
}
```

---

### 4. Go Server & Client Implementation (`google.golang.org/grpc`)

gRPC-Go generates a server interface (`OrderServiceServer`), a forward-compatible base struct (`UnimplementedOrderServiceServer`), and a client stub (`OrderServiceClient`).

- **Server Best Practices**:
  - **Always embed `pb.Unimplemented<Service>Server`**: Required by `protoc-gen-go-grpc` so adding a new RPC to `.proto` does not break compilation of existing server implementations (unimplemented methods return `codes.Unimplemented`).
  - **Graceful Shutdown**: Call `grpcServer.GracefulStop()` on `SIGTERM`/`SIGINT` so the server stops accepting new RPCs, drains in-flight requests, and sends HTTP/2 `GOAWAY` frames cleanly.
- **Client Best Practices (`grpc.NewClient` vs. `grpc.Dial`)**:
  - Use **`grpc.NewClient(target, opts...)`** (introduced in gRPC-Go v1.63+); `grpc.Dial` and `grpc.DialContext` are deprecated.
  - `grpc.NewClient` creates a lazy channel with **zero synchronous network I/O** (connects on the first RPC or explicit `conn.Connect()`), defaults to the `dns:///` name resolver (instead of `passthrough:///`), and requires explicit transport credentials (`credentials.NewTLS(...)` in production or `insecure.NewCredentials()` for local dev).
  - **Reuse a single `*grpc.ClientConn` across goroutines**: A `ClientConn` is concurrency-safe, manages connection pooling/reconnection automatically, and multiplexes all RPCs over HTTP/2. Never dial per request.

```go
// server/main.go
package main

import (
	"context"
	"fmt"
	"log/slog"
	"net"
	"os"
	"os/signal"
	"syscall"
	"time"

	ordersv1 "github.com/acme/orders/gen/orders/v1"
	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/status"
)

type orderServer struct {
	ordersv1.UnimplementedOrderServiceServer
}

// Unary RPC handler
func (s *orderServer) GetOrder(ctx context.Context, req *ordersv1.GetOrderRequest) (*ordersv1.GetOrderResponse, error) {
	if req.GetId() == "" {
		return nil, status.Error(codes.InvalidArgument, "order id is required")
	}
	return &ordersv1.GetOrderResponse{
		Id:     req.GetId(),
		Status: "PAID",
	}, nil
}

// Server-streaming RPC handler
func (s *orderServer) WatchOrders(req *ordersv1.WatchOrdersRequest, stream grpc.ServerStreamingServer[ordersv1.OrderEvent]) error {
	events := []string{"CREATED", "PAID", "SHIPPED"}
	for _, ev := range events {
		select {
		case <-stream.Context().Done():
			return status.FromContextError(stream.Context().Err()).Err()
		case <-time.After(200 * time.Millisecond):
			if err := stream.Send(&ordersv1.OrderEvent{
				OrderId:   "ord-1001",
				EventType: ev,
			}); err != nil {
				return err
			}
		}
	}
	return nil
}

func main() {
	lis, err := net.Listen("tcp", ":50051")
	if err != nil {
		slog.Error("listen failed", "err", err)
		os.Exit(1)
	}

	srv := grpc.NewServer()
	ordersv1.RegisterOrderServiceServer(srv, &orderServer{})

	go func() {
		slog.Info("gRPC server listening", "addr", lis.Addr().String())
		if err := srv.Serve(lis); err != nil {
			slog.Error("serve failed", "err", err)
		}
	}()

	stop := make(chan os.Signal, 1)
	signal.Notify(stop, syscall.SIGINT, syscall.SIGTERM)
	<-stop

	slog.Info("draining in-flight RPCs...")
	srv.GracefulStop()
	fmt.Println("server stopped cleanly")
}
```

```go
// client/main.go
package main

import (
	"context"
	"errors"
	"fmt"
	"io"
	"log"
	"time"

	ordersv1 "github.com/acme/orders/gen/orders/v1"
	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
	"google.golang.org/grpc/metadata"
	"google.golang.org/grpc/status"
)

func main() {
	// Use credentials.NewTLS(tlsConfig) in production
	conn, err := grpc.NewClient(
		"localhost:50051",
		grpc.WithTransportCredentials(insecure.NewCredentials()),
	)
	if err != nil {
		log.Fatalf("new client: %v", err)
	}
	defer conn.Close()

	client := ordersv1.NewOrderServiceClient(conn)

	// Attach deadline and outgoing metadata
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()
	ctx = metadata.AppendToOutgoingContext(ctx, "authorization", "Bearer secret-token")

	// 1. Unary call
	resp, err := client.GetOrder(ctx, &ordersv1.GetOrderRequest{Id: "ord-1001"})
	if err != nil {
		st, _ := status.FromError(err)
		log.Fatalf("GetOrder failed: code=%s msg=%s", st.Code(), st.Message())
	}
	fmt.Printf("Unary response: id=%s status=%s\n", resp.GetId(), resp.GetStatus())

	// 2. Server-streaming call
	stream, err := client.WatchOrders(ctx, &ordersv1.WatchOrdersRequest{CustomerId: "cust-42"})
	if err != nil {
		log.Fatalf("WatchOrders: %v", err)
	}
	for {
		ev, err := stream.Recv()
		if errors.Is(err, io.EOF) {
			break // Server closed the stream cleanly
		}
		if err != nil {
			log.Fatalf("stream recv: %v", err)
		}
		fmt.Printf("Stream event: order=%s type=%s\n", ev.GetOrderId(), ev.GetEventType())
	}
}
```

---

### 5. gRPC Interceptors in Go

**Interceptors** are the gRPC equivalent of HTTP middleware. Because unary RPCs exchange a single request/response whereas streaming RPCs operate on an open stream, gRPC defines **four distinct interceptor types**—two on the server and two on the client.

| Interceptor Type                | Side   | RPC Kind  | Go Function Signature                                                                                                                    |
| :------------------------------ | :----- | :-------- | :--------------------------------------------------------------------------------------------------------------------------------------- |
| `grpc.UnaryServerInterceptor`   | Server | Unary     | `func(ctx context.Context, req any, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (any, error)`                                 |
| `grpc.StreamServerInterceptor`  | Server | Streaming | `func(srv any, ss grpc.ServerStream, info *grpc.StreamServerInfo, handler grpc.StreamHandler) error`                                     |
| `grpc.UnaryClientInterceptor`   | Client | Unary     | `func(ctx context.Context, method string, req, reply any, cc *grpc.ClientConn, invoker grpc.UnaryInvoker, opts ...grpc.CallOption) error` |
| `grpc.StreamClientInterceptor`  | Client | Streaming | `func(ctx context.Context, desc *grpc.StreamDesc, cc *grpc.ClientConn, method string, streamer grpc.Streamer, opts ...grpc.CallOption) (grpc.ClientStream, error)` |

- **Chaining & Execution Order (Onion Model)**:
  - Register multiple interceptors with `grpc.ChainUnaryInterceptor(i1, i2, i3)` and `grpc.ChainStreamInterceptor(s1, s2, s3)` (or `grpc.WithChainUnaryInterceptor` / `grpc.WithChainStreamInterceptor` on clients).
  - Interceptors execute **FIFO on entry** (`i1` → `i2` → `i3` → `handler`) and **LIFO on exit** (`handler` → `i3` → `i2` → `i1`).
  - **Recommended Server Order**:
    1. **Logging / Request ID** (outermost: logs total latency and final status code, including auth failures and recovered panics).
    2. **Panic Recovery** (catches panics in downstream interceptors or handlers and converts them into `codes.Internal`).
    3. **Authentication / Authorization** (validates credentials and injects caller identity into `ctx`; short-circuits before validation/handler on failure).
    4. **Input Validation / Rate Limiting** (innermost before the business handler).

#### Interaction

```mermaid
sequenceDiagram
    participant Client as gRPC Client
    participant Log as 1. Logging Interceptor
    participant Rec as 2. Recovery Interceptor
    participant Auth as 3. Auth Interceptor
    participant Handler as OrderService Handler

    Client->>Log: GetOrder(ctx, req)
    Log->>Rec: next(ctx, req)
    Rec->>Auth: next(ctx, req)
    Auth->>Handler: handler(ctxWithUser, req)
    Handler-->>Auth: resp, err
    Auth-->>Rec: resp, err
    Rec-->>Log: resp, err (or recovered codes.Internal)
    Log-->>Client: resp, err (logs method, duration, code)
```

#### a. Unary Server Interceptors: Logging, Panic Recovery & Auth

```go
package interceptors

import (
	"context"
	"log/slog"
	"runtime/debug"
	"strings"
	"time"

	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/metadata"
	"google.golang.org/grpc/status"
)

type ctxKey string

const userIDKey ctxKey = "user_id"

func UserIDFromContext(ctx context.Context) (string, bool) {
	id, ok := ctx.Value(userIDKey).(string)
	return id, ok
}

// 1. Structured logging & latency interceptor
func LoggingUnaryInterceptor(logger *slog.Logger) grpc.UnaryServerInterceptor {
	return func(ctx context.Context, req any, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (any, error) {
		start := time.Now()
		resp, err := handler(ctx, req)
		code := status.Code(err)

		logger.Info("grpc unary request",
			"method", info.FullMethod,
			"code", code.String(),
			"duration_ms", time.Since(start).Milliseconds(),
			"err", err,
		)
		return resp, err
	}
}

// 2. Panic recovery interceptor (prevents a single panicking RPC from crashing the process)
func RecoveryUnaryInterceptor(logger *slog.Logger) grpc.UnaryServerInterceptor {
	return func(ctx context.Context, req any, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (resp any, err error) {
		defer func() {
			if r := recover(); r != nil {
				logger.Error("grpc handler panicked",
					"method", info.FullMethod,
					"panic", r,
					"stack", string(debug.Stack()),
				)
				err = status.Error(codes.Internal, "internal server error")
			}
		}()
		return handler(ctx, req)
	}
}

// 3. Bearer token authentication interceptor
func AuthUnaryInterceptor(validateToken func(string) (string, error)) grpc.UnaryServerInterceptor {
	return func(ctx context.Context, req any, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (any, error) {
		// Allow health checks without auth
		if strings.HasPrefix(info.FullMethod, "/grpc.health.v1.Health/") {
			return handler(ctx, req)
		}

		md, ok := metadata.FromIncomingContext(ctx)
		if !ok {
			return nil, status.Error(codes.Unauthenticated, "missing metadata")
		}
		values := md.Get("authorization")
		if len(values) == 0 || !strings.HasPrefix(values[0], "Bearer ") {
			return nil, status.Error(codes.Unauthenticated, "missing bearer token")
		}

		userID, err := validateToken(strings.TrimPrefix(values[0], "Bearer "))
		if err != nil {
			return nil, status.Error(codes.Unauthenticated, "invalid token")
		}

		ctx = context.WithValue(ctx, userIDKey, userID)
		return handler(ctx, req)
	}
}
```

#### b. Stream Server Interceptors & Wrapping `grpc.ServerStream`

Unlike unary interceptors, `StreamServerInterceptor` does **not** receive `ctx` as a separate parameter—the context lives inside `ss.Context()`. To inject values (like an authenticated `user_id`) or inspect individual streamed messages, embed `grpc.ServerStream` in a wrapper struct and override `Context()`, `RecvMsg(m any)`, or `SendMsg(m any)`.

```go
package interceptors

import (
	"context"
	"log/slog"
	"strings"
	"time"

	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/metadata"
	"google.golang.org/grpc/status"
)

// wrappedServerStream overrides Context() and optionally tracks per-message Send/Recv.
type wrappedServerStream struct {
	grpc.ServerStream
	ctx       context.Context
	recvCount int
	sendCount int
}

func (w *wrappedServerStream) Context() context.Context {
	return w.ctx
}

func (w *wrappedServerStream) RecvMsg(m any) error {
	err := w.ServerStream.RecvMsg(m)
	if err == nil {
		w.recvCount++
	}
	return err
}

func (w *wrappedServerStream) SendMsg(m any) error {
	err := w.ServerStream.SendMsg(m)
	if err == nil {
		w.sendCount++
	}
	return err
}

func AuthAndLoggingStreamInterceptor(
	logger *slog.Logger,
	validateToken func(string) (string, error),
) grpc.StreamServerInterceptor {
	return func(srv any, ss grpc.ServerStream, info *grpc.StreamServerInfo, handler grpc.StreamHandler) error {
		start := time.Now()
		ctx := ss.Context()

		md, ok := metadata.FromIncomingContext(ctx)
		if !ok || len(md.Get("authorization")) == 0 {
			return status.Error(codes.Unauthenticated, "missing bearer token")
		}
		token := strings.TrimPrefix(md.Get("authorization")[0], "Bearer ")
		userID, err := validateToken(token)
		if err != nil {
			return status.Error(codes.Unauthenticated, "invalid token")
		}

		wrapped := &wrappedServerStream{
			ServerStream: ss,
			ctx:          context.WithValue(ctx, userIDKey, userID),
		}

		err = handler(srv, wrapped)
		logger.Info("grpc stream completed",
			"method", info.FullMethod,
			"user_id", userID,
			"recv_msgs", wrapped.recvCount,
			"send_msgs", wrapped.sendCount,
			"code", status.Code(err).String(),
			"duration_ms", time.Since(start).Milliseconds(),
		)
		return err
	}
}
```

#### c. Client Interceptors & Wiring Everything Together

Client interceptors run before requests leave the process—ideal for enforcing default timeouts, attaching `x-request-id` / auth tokens, and logging outbound RPC latency.

```go
package interceptors

import (
	"context"
	"log/slog"
	"time"

	"google.golang.org/grpc"
	"google.golang.org/grpc/metadata"
	"google.golang.org/grpc/status"
)

// Client unary interceptor: enforces a default timeout and attaches a request ID
func DefaultTimeoutAndLoggingClientInterceptor(
	logger *slog.Logger,
	defaultTimeout time.Duration,
) grpc.UnaryClientInterceptor {
	return func(
		ctx context.Context,
		method string,
		req, reply any,
		cc *grpc.ClientConn,
		invoker grpc.UnaryInvoker,
		opts ...grpc.CallOption,
	) error {
		if _, hasDeadline := ctx.Deadline(); !hasDeadline {
			var cancel context.CancelFunc
			ctx, cancel = context.WithTimeout(ctx, defaultTimeout)
			defer cancel()
		}

		ctx = metadata.AppendToOutgoingContext(ctx, "x-client-service", "checkout-api")

		start := time.Now()
		err := invoker(ctx, method, req, reply, cc, opts...)
		logger.Info("grpc client call",
			"method", method,
			"code", status.Code(err).String(),
			"duration_ms", time.Since(start).Milliseconds(),
		)
		return err
	}
}

// Wiring chained interceptors on server and client
func NewConfiguredServer(logger *slog.Logger, validateToken func(string) (string, error)) *grpc.Server {
	return grpc.NewServer(
		grpc.ChainUnaryInterceptor(
			LoggingUnaryInterceptor(logger),
			RecoveryUnaryInterceptor(logger),
			AuthUnaryInterceptor(validateToken),
		),
		grpc.ChainStreamInterceptor(
			AuthAndLoggingStreamInterceptor(logger, validateToken),
		),
	)
}
```

#### d. Interceptors vs. `stats.Handler`

In Go, gRPC also exposes `google.golang.org/grpc/stats.Handler` (`grpc.StatsHandler(...)`). Choose the right hook based on the abstraction layer you need:

| Capability                             | Interceptors (`Unary`/`Stream`)                      | `stats.Handler` (`TagRPC`, `HandleRPC`, `HandleConn`) |
| :------------------------------------- | :--------------------------------------------------- | :---------------------------------------------------- |
| **Modify / short-circuit request**     | Yes (reject unauthenticated/invalid calls early)     | No (read-only observation hook)                       |
| **Access typed Protobuf `req`/`resp`** | Yes                                                  | Indirectly (via `InPayload`/`OutPayload` events)      |
| **See wire sizes & compression**       | No                                                   | Yes (`WireLength`, compressed vs. uncompressed bytes) |
| **See connection lifecycle events**    | No                                                   | Yes (`ConnBegin`, `ConnEnd`)                          |
| **OpenTelemetry (`otelgrpc`)**         | Deprecated in favor of `stats.Handler`               | **Recommended** (`otelgrpc.NewServerHandler()`)       |

> [!IMPORTANT]
> **Prefer `stats.Handler` for Telemetry**: OpenTelemetry's `otelgrpc` migrated from interceptors to `grpc.StatsHandler(otelgrpc.NewServerHandler())` because `stats.Handler` runs outside interceptors, accurately capturing full wire duration, payload sizes, and connection-level errors even if an interceptor short-circuits.

---

### 6. Production Operations: Load Balancing, Keepalive & Health Checks

HTTP/2's persistent connections introduce operational subtleties that do not exist in HTTP/1.1 REST services.

- **The L4 Load Balancing Trap**:
  - Because gRPC multiplexes all RPCs over a single persistent TCP connection, a standard **L4 (TCP) load balancer** (such as a default Kubernetes `ClusterIP` Service) pins every RPC from a client to the **single backend pod** selected at connection time—causing severe load imbalance when autoscaling.
  - **Solutions**:
    - **L7 Proxy (Sidecar or Gateway)**: Envoy, Istio, Linkerd, or NGINX with HTTP/2 gRPC upstream splits RPCs per request across all healthy pods.
    - **Client-Side Load Balancing**: Pair a Kubernetes **Headless Service** (`clusterIP: None`) with gRPC's built-in `round_robin` policy (`grpc.WithDefaultServiceConfig(...)`) or xDS control plane.
    - **Server-Side Connection Age (`MaxConnectionAge`)**: Force clients to periodically reconnect and re-resolve DNS when scaling pods up behind L4 proxies.
- **Keepalive & Connection Lifecycle**:
  - Configure `keepalive.ServerParameters` (`MaxConnectionIdle`, `MaxConnectionAge`, `MaxConnectionAgeGrace`, `Time`, `Timeout`) and `keepalive.EnforcementPolicy` so dead TCP connections are detected quickly without triggering `ENHANCE_YOUR_CALM` (`GOAWAY` too_many_pings) errors from aggressive client pings.
- **Standard Health Checking (`grpc.health.v1`)**:
  - Register `google.golang.org/grpc/health` (`health.NewServer()`) on your `grpc.Server`. Kubernetes (v1.24+) supports native `grpc` liveness and readiness probes directly against this protocol without sidecar binaries.

```go
package ops

import (
	"time"

	"google.golang.org/grpc"
	"google.golang.org/grpc/health"
	healthpb "google.golang.org/grpc/health/grpc_health_v1"
	"google.golang.org/grpc/keepalive"
)

func NewProductionServer() (*grpc.Server, *health.Server) {
	srv := grpc.NewServer(
		grpc.KeepaliveParams(keepalive.ServerParameters{
			MaxConnectionIdle:     5 * time.Minute,
			MaxConnectionAge:      15 * time.Minute, // Forces periodic DNS re-resolution
			MaxConnectionAgeGrace: 30 * time.Second,
			Time:                  2 * time.Minute,
			Timeout:               20 * time.Second,
		}),
		grpc.KeepaliveEnforcementPolicy(keepalive.EnforcementPolicy{
			MinTime:             30 * time.Second, // Minimum interval between client pings
			PermitWithoutStream: true,
		}),
	)

	healthSrv := health.NewServer()
	healthSrv.SetServingStatus("", healthpb.HealthCheckResponse_SERVING)
	healthpb.RegisterHealthServer(srv, healthSrv)

	return srv, healthSrv
}
```
