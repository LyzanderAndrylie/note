# Service Observability with OpenTelemetry, Prometheus, and Grafana Loki

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Nov 12, 2026               |
| Last Updated  | Dec 6, 2026                |

## References

- [OpenTelemetry Go Documentation](https://opentelemetry.io/docs/languages/go/): Official OpenTelemetry Go SDK guide for tracing, metrics, and context propagation
- [OpenTelemetry JS Browser Instrumentation](https://opentelemetry.io/docs/languages/js/getting-started/browser/): Frontend `WebTracerProvider`, Fetch/XHR instrumentation, and CORS `traceparent` propagation
- [OpenTelemetry Sampling Specification](https://opentelemetry.io/docs/specs/otel/trace/sdk/#sampling): Head sampling, `ParentBased` sampler rules, and `trace-flags` propagation
- [OpenTelemetry Collector Tail Sampling Processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor): `decision_wait`, policy evaluation, and stateful trace buffering
- [Grafana Loki Documentation](https://grafana.com/docs/loki/latest/): Architecture, log stream indexing model, and LogQL syntax
- [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/): Dimensional metrics data model, instrument types, and PromQL fundamentals
- [W3C Trace Context Specification](https://www.w3.org/TR/trace-context/): Standard HTTP headers (`traceparent`, `tracestate`) for distributed context propagation
- [loki.md](./loki.md): Deep dive into Grafana Loki architecture, TSDB v13 storage, structured metadata, and operations
- [logql.md](./logql.md): Complete LogQL reference for log pipelines, parsers, metric queries, and query optimization
- [outbox.md](./outbox.md): Reliable message publication across distributed systems requiring end-to-end trace propagation
- [dlq.md](./dlq.md): Dead-letter queue processing requiring tracing and error monitoring
- [backpressure.md](./backpressure.md): Rate monitoring and saturation metrics in distributed pipelines

## Description

Service observability is the capability to infer the internal health, latency profiles, and failure modes of distributed systems by analyzing external outputs across three correlated telemetry signals: distributed traces, numerical metrics, and structured logs. It eliminates operational guesswork by linking macro-level symptom alerts (metrics) to individual request journeys (traces) and granular event contexts (logs).

## Concepts

### 1. The Triad of Telemetry: Correlating Traces, Metrics, and Logs

Metrics alert on symptoms, traces isolate bottlenecks across service boundaries, and logs reveal exact root causes; unifying all three via shared identifiers transforms isolated data into an actionable diagnostic graph.

- **Metrics (What is broken?)**: Aggregable, fixed-size numerical timeseries over fixed time windows. Ideal for real-time dashboards, alerting (SLIs/SLOs), and trend analysis without proportional storage scaling.
- **Traces (Where is the problem?)**: Directed Acyclic Graphs (DAGs) of timed operations (spans) representing a single request moving across process and network boundaries.
- **Logs (Why did it happen?)**: Discrete, timestamped event strings or structured JSON objects detailing internal application decisions, input states, and runtime stack traces.
- **The Exemplar & Correlation Bridge**: During metric observations with an active sampled trace, the SDK attaches the current `trace_id` as an **exemplar** to the corresponding histogram bucket reservoir without increasing metric cardinality. During incidents or latency spikes, clicking an exemplar directly opens the matching distributed trace in Tempo/Jaeger, which in turn queries Grafana Loki logs bearing that exact `trace_id`.
  - **Reservoir Storage**: To avoid unbounded memory growth, each histogram bucket holds an Exemplar Reservoir (typically storing only the most recent 1–2 samples per bucket over a scrape interval).

| Signal | Primary Data Structure | Cardinality Tolerance | Storage Cost Growth Factor | Primary Diagnostic Role |
| :--- | :--- | :--- | :--- | :--- |
| **Metrics** | Counter, Gauge, Histogram buckets | Strictly low | Proportional to label combinations | Rapid symptom detection & alerting |
| **Traces** | Spans with DAG parent-child hierarchy | High (unique per request) | Proportional to request traffic & sampling | Latency breakdown & distributed bottlenecks |
| **Logs** | Chronological byte streams / JSON payloads | High inside payload, strictly low in labels | Proportional to event volume and verbosity | Granular error details & code-level state |

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor OnCall as "On-Call Engineer"
    participant Prom as "Prometheus / Mimir (Metrics)"
    participant Tempo as "Grafana Tempo (Traces)"
    participant Loki as "Grafana Loki (Logs)"

    Prom ->> OnCall: Alert: HTTP 500 error rate > 1% on /orders
    OnCall ->> Prom: Inspect error rate graph & click Exemplar point
    Prom -->> Tempo: Jump to Trace ID ("4bf92f3577b34da6a3ce929d0e0e4736")
    OnCall ->> Tempo: View waterfall span: order-service -> payment-service (FAILED)
    Tempo -->> Loki: Query logs with trace_id="4bf92f3577b34da6a3ce929d0e0e4736"
    Loki ->> OnCall: Display log: "Postgres connection pool exhausted (timeout 2000ms)"
```

---

### 2. Distributed Tracing with OpenTelemetry in Go

Spans model nested units of execution, carrying trace context across network boundaries to construct an end-to-end distributed execution graph.

- **Trace and Span Hierarchy**: A trace consists of a single root span created when a request enters the system (either in the frontend browser or at the edge gateway), followed by child spans created by downstream functions, databases, and microservices.
- **W3C Trace Context**: Distributed context is propagated across HTTP/gRPC boundaries using standard headers:
  - `traceparent`: Fixed 4-field hyphen-delimited header (`version-trace_id-parent_span_id-trace_flags`), e.g., `00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01`:
    - `version` (`00`): W3C spec version (1 byte).
    - `trace_id` (16 bytes / 32 hex chars): Globally unique ID shared by every span in the trace.
    - `parent_span_id` (8 bytes / 16 hex chars): Span ID of the immediate caller; replaced at every hop.
    - `trace_flags` (1 byte / 2 hex chars): Bitfield where `01` means **sampled** (caller recorded this trace) and `00` means **not sampled**.
  - `tracestate`: Vendor-specific key-value pairs propagated alongside `traceparent`.
- **Context Passing in Go**: `context.Context` is the universal vehicle for in-process trace propagation. Never discard or recreate `context.Background()` inside an active request pipeline.

> [!IMPORTANT]
> Always end child spans with `defer span.End()` immediately after creation. Failing to end a span causes memory leaks in the tracer's in-memory batch processor and drops telemetry.

#### a. Frontend-to-Backend `traceparent` Propagation

Propagating `traceparent` from the browser links user interactions (page loads, button clicks, `fetch`/XHR calls) directly to backend service spans and database queries in a single waterfall trace.

- **Browser Root Span & Auto-Injection**: `@opentelemetry/sdk-trace-web` with `@opentelemetry/instrumentation-fetch` (or `XMLHttpRequestInstrumentation`) patches `window.fetch` / `XMLHttpRequest`, starts a client span per outgoing request, and uses `W3CTraceContextPropagator` to attach the `traceparent` header automatically.
- **CORS Allowlist (Both Sides Required)**: Adding `traceparent` makes cross-origin requests non-simple, triggering a browser `OPTIONS` preflight:
  - **Frontend**: Configure `propagateTraceHeaderCorsUrls` with an explicit regex/origin allowlist for your own APIs so `traceparent` is never leaked to third-party domains (which may reject unknown headers).
  - **Backend / API Gateway**: Include `traceparent` and `tracestate` in `Access-Control-Allow-Headers` on CORS responses; otherwise the browser blocks the request.
- **Hop-by-Hop Header Mutation**: Every service extracts `traceparent`, preserves the same `trace_id`, creates a new child `span_id`, and injects a **new** `traceparent` containing its own `span_id` as `parent_span_id` on downstream calls.
- **Untrusted Client Boundary**: Public browsers are untrusted—a malicious or buggy client can send `traceparent` with `trace_flags=01` on every request to force 100% sampling (telemetry DoS) or reuse a static `trace_id`. At public API gateways, either override the remote sampling decision with a bounded sampler (see Section 3b) or start a fresh backend root trace linked to the browser span via an OTel **Span Link**.

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant FE as "Browser SPA (OTel JS)"
    participant GW as "API Gateway (Go)"
    participant OrderSvc as "Order Service (Go)"
    participant DB as "PostgreSQL"

    Note over FE: User clicks "Checkout"<br/>Root Span: "click -> POST /api/v1/orders"<br/>trace_id=4bf9..., span_id=aaaa..., flags=01
    FE ->> GW: OPTIONS /api/v1/orders (CORS preflight)
    GW -->> FE: 204 (Access-Control-Allow-Headers: traceparent, tracestate)
    FE ->> GW: POST /api/v1/orders<br/>traceparent: 00-4bf9...-aaaa...-01
    Note over GW: Extract trace_id=4bf9..., parent=aaaa...<br/>Start Server Span (span_id=bbbb...)
    GW ->> OrderSvc: POST /orders<br/>traceparent: 00-4bf9...-bbbb...-01
    Note over OrderSvc: Extract trace_id=4bf9..., parent=bbbb...<br/>Start Server Span (span_id=cccc...)
    OrderSvc ->> DB: SQL: INSERT INTO orders ...
    Note over OrderSvc: Child Span "db.query" (parent=cccc...)
    DB -->> OrderSvc: Query complete (OK)
    OrderSvc -->> GW: HTTP 201 Created
    GW -->> FE: HTTP 201 Created
```

```ts
// tracing.ts — Browser OTel initialization with CORS-safe traceparent propagation
import { WebTracerProvider } from '@opentelemetry/sdk-trace-web';
import { BatchSpanProcessor } from '@opentelemetry/sdk-trace-base';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { ZoneContextManager } from '@opentelemetry/context-zone';
import { W3CTraceContextPropagator } from '@opentelemetry/core';
import { registerInstrumentations } from '@opentelemetry/instrumentation';
import { FetchInstrumentation } from '@opentelemetry/instrumentation-fetch';
import { resourceFromAttributes } from '@opentelemetry/resources';
import { ATTR_SERVICE_NAME } from '@opentelemetry/semantic-conventions';

const exporter = new OTLPTraceExporter({
  // Route browser spans through a dedicated public/edge collector endpoint
  url: 'https://otel.example.com/v1/traces',
});

const provider = new WebTracerProvider({
  resource: resourceFromAttributes({ [ATTR_SERVICE_NAME]: 'checkout-web-fe' }),
  spanProcessors: [new BatchSpanProcessor(exporter)],
});

provider.register({
  contextManager: new ZoneContextManager(),
  propagator: new W3CTraceContextPropagator(),
});

registerInstrumentations({
  instrumentations: [
    new FetchInstrumentation({
      // Only inject `traceparent` on requests to our own backend origins
      propagateTraceHeaderCorsUrls: [/^https:\/\/api\.example\.com\/.*/],
      clearTimingResources: true,
    }),
  ],
});

// Any subsequent fetch('https://api.example.com/api/v1/orders', { method: 'POST' })
// automatically carries: traceparent: 00-<trace_id>-<fe_span_id>-01
```

#### b. End-to-End Tracing Implementation in Go

This copy-pasteable example demonstrates initializing the OpenTelemetry TracerProvider with an OTLP HTTP exporter, propagating context across an HTTP handler, and recording child spans with error status codes.

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"log"
	"net/http"
	"time"

	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/codes"
	"go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp"
	"go.opentelemetry.io/otel/propagation"
	"go.opentelemetry.io/otel/sdk/resource"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	semconv "go.opentelemetry.io/otel/semconv/v1.26.0"
	"go.opentelemetry.io/otel/trace"
)

// initTracer configures and registers the OpenTelemetry TracerProvider and W3C Propagator.
func initTracer(ctx context.Context, serviceName string) (*sdktrace.TracerProvider, error) {
	// 1. Configure OTLP HTTP exporter to ship span batches to the OpenTelemetry Collector
	exporter, err := otlptracehttp.New(ctx,
		otlptracehttp.WithEndpoint("localhost:4318"),
		otlptracehttp.WithInsecure(),
	)
	if err != nil {
		return nil, fmt.Errorf("create trace exporter: %w", err)
	}

	// 2. Resource: Represents the entity producing telemetry (e.g., service name, environment, host).
	// These static attributes are stamped automatically onto every span, metric, and log line,
	// enabling backend filters (e.g. Tempo service dropdown) without manual tagging on every call.
	res, err := resource.New(ctx,
		resource.WithAttributes(
			semconv.ServiceNameKey.String(serviceName),
			attribute.String("environment", "production"),
		),
	)
	if err != nil {
		return nil, fmt.Errorf("create resource: %w", err)
	}

	// 3. Initialize TracerProvider with in-memory batching and sampling policy.
	// Use AlwaysSample() when delegating sampling to Collector tail_sampling,
	// or ParentBased(TraceIDRatioBased(0.1)) for head sampling (see Section 3).
	tp := sdktrace.NewTracerProvider(
		sdktrace.WithBatcher(exporter),
		sdktrace.WithResource(res),
		sdktrace.WithSampler(sdktrace.AlwaysSample()),
	)

	// 4. Register TracerProvider globally across the process
	otel.SetTracerProvider(tp)

	// 5. Register W3C TraceContext propagator globally:
	// Enables extracting/injecting 'traceparent' and 'tracestate' HTTP headers across network boundaries
	otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(
		propagation.TraceContext{},
		propagation.Baggage{},
	))

	return tp, nil
}

// orderHandler represents Order Service receiving a request from API Gateway.
// Corresponds to Steps 3, 4, 5, 6, and 7 in the interaction sequence diagram.
func orderHandler(w http.ResponseWriter, r *http.Request) {
	// [Interaction Step 3 -> 4: Context Extraction]
	// Extract incoming W3C 'traceparent' header injected by upstream (e.g., API Gateway).
	// If valid, ctx now contains the remote parent TraceID & SpanID.
	propagator := otel.GetTextMapPropagator()
	ctx := propagator.Extract(r.Context(), propagation.HeaderCarrier(r.Header))

	// [Interaction Step 4: Start Server Child Span]
	// Start server span bound to the extracted parent context, inheriting the same TraceID.
	tracer := otel.GetTracerProvider().Tracer("order-service")
	ctx, span := tracer.Start(ctx, "HTTP "+r.Method+" "+r.URL.Path,
		trace.WithSpanKind(trace.SpanKindServer),
		trace.WithAttributes(
			attribute.String("http.route", "/orders"),
			attribute.String("http.method", r.Method),
		),
	)
	// Essential: span.End() records completion timestamp and flushes span to the batcher.
	defer span.End()

	// [Interaction Step 5: In-Process Context Propagation]
	// Pass ctx carrying the active server span to downstream operations (e.g., database query).
	if err := executeDatabaseOperation(ctx, tracer); err != nil {
		// [Error Recording]: Mark span as failed in waterfall traces (e.g., Tempo / Jaeger)
		span.RecordError(err)
		span.SetStatus(codes.Error, err.Error())
		http.Error(w, "internal server error", http.StatusInternalServerError)
		return
	}

	// [Interaction Step 7: Finalize Success Status & Emit HTTP Response]
	span.SetStatus(codes.Ok, "success")
	w.WriteHeader(http.StatusCreated)
	w.Write([]byte(`{"status":"created"}`))
}

// executeDatabaseOperation executes a database query under a dedicated client child span.
// Corresponds to Steps 5 & 6 in the interaction sequence diagram.
func executeDatabaseOperation(ctx context.Context, tracer trace.Tracer) error {
	// [Interaction Step 5: Start DB Child Span]
	// SpanKindClient indicates an outbound boundary call; inherits parent trace context from ctx.
	ctx, span := tracer.Start(ctx, "db.execute: insert_order",
		trace.WithSpanKind(trace.SpanKindClient),
		trace.WithAttributes(
			attribute.String("db.system", "postgresql"),
			attribute.String("db.statement", "INSERT INTO orders (id) VALUES ($1)"),
		),
	)
	defer span.End()

	// Simulate transient timeout / query execution
	time.Sleep(20 * time.Millisecond)

	// [Interaction Step 6: Query Result Evaluation & Error Tagging]
	err := errors.New("pq: connection pool timeout")
	if err != nil {
		span.RecordError(err)
		span.SetStatus(codes.Error, err.Error())
		return err
	}
	return nil
}

func main() {
	ctx := context.Background()
	tp, err := initTracer(ctx, "order-service")
	if err != nil {
		log.Fatalf("failed to init tracer: %v", err)
	}

	// [Graceful Telemetry Flush]:
	// Flushes all in-memory span batches to the OTLP collector before the application process exits.
	defer func() {
		shutdownCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()
		if err := tp.Shutdown(shutdownCtx); err != nil {
			log.Printf("tracer shutdown error: %v", err)
		}
	}()

	http.HandleFunc("/orders", orderHandler)
	log.Println("Server running on :8080")
	// http.ListenAndServe(":8080", nil)
}
```

---

### 3. Trace Sampling: Head, Parent-Based, and Tail Sampling

Sampling controls trace ingestion and storage cost by choosing which traces to keep—at trace start (head sampling), by inheriting an upstream flag (parent-based sampling), or after all spans finish at the collector (tail sampling).

| Strategy | Decision Point | Where It Runs | Sees Errors / Latency? | Primary Trade-Off |
| :--- | :--- | :--- | :--- | :--- |
| **Head Sampling** | Root span creation | Application SDK (FE / Edge) | No | Lowest CPU/network overhead, but drops rare errors at the same rate as healthy traffic |
| **Parent-Based Sampling** | Child span creation | Downstream Application SDKs | No (inherits upstream) | Prevents broken/partial traces across services; depends on trusting upstream `trace_flags` |
| **Tail Sampling** | After `decision_wait` expires | OTel Collector Gateway | Yes (full trace) | Keeps 100% of errors & slow traces, but requires 100% SDK export, RAM buffering, and trace-ID-aware routing |

#### a. Head Sampling

Head sampling decides whether to record a trace the moment the **root span** starts, before any downstream work occurs.

- **Built-In SDK Samplers**:
  - `AlwaysSample`: Records and exports 100% of traces (required when deferring sampling to Collector tail sampling).
  - `NeverSample`: Drops all traces.
  - `TraceIDRatioBased(ratio)`: Deterministically hashes the 16-byte `trace_id` to sample a fixed fraction (e.g., `0.1` = 10%).
- **Propagating the Decision**: The root SDK writes the decision into `traceparent`'s `trace_flags` byte (`01` = sampled, `00` = not sampled) so downstream services do not have to guess.
- **Core Limitation**: Because the decision happens at $t = 0$, a 5% head sampler discards 95% of HTTP 500s and p99 latency spikes.

#### b. Parent-Based Sampling (`ParentBased`)

`ParentBased` is a composite head sampler that inspects the incoming `SpanContext` extracted from `traceparent` so every service in a call chain makes the **same** keep/drop decision, preventing orphaned or half-missing traces.

- **Why It Matters**: If Service A and Service B both configure standalone `TraceIDRatioBased(0.1)` (or different ratios), Service A may drop its span while Service B records its child span, breaking waterfall views in Tempo.
- **Five Delegate Cases**: `ParentBased` routes each span to one of five sub-samplers based on whether a parent exists, whether it is remote (cross-network) or local (in-process), and its `trace_flags` bit:

| Incoming Span Context | Default `ParentBased` Behavior | Purpose |
| :--- | :--- | :--- |
| **No Parent (Root Span)** | Delegates to `root` sampler (e.g., `TraceIDRatioBased(0.1)`) | Makes the initial head-sampling decision at the entry point |
| **Remote Parent, Sampled (`flags=01`)** | `AlwaysSample` | Keeps child spans so the upstream sampled trace stays complete |
| **Remote Parent, Not Sampled (`flags=00`)** | `NeverSample` | Drops child spans to avoid orphaned fragments |
| **Local Parent, Sampled** | `AlwaysSample` | Keeps in-process child spans within a sampled request |
| **Local Parent, Not Sampled** | `NeverSample` | Drops in-process child spans within an unsampled request |

- **Protecting Edge Gateways from Untrusted Frontends**: Public browsers can forge `trace_flags=01` on every request. At a public API Gateway, override `WithRemoteParentSampled` with a bounded ratio sampler so external clients cannot force 100% sampling, while internal microservices keep the default `ParentBased` to honor the gateway's decision.

```go
package main

import (
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
)

// internalServiceSampler honors upstream traceparent flags and samples 10% of new root traces.
func internalServiceSampler() sdktrace.Sampler {
	return sdktrace.ParentBased(
		sdktrace.TraceIDRatioBased(0.1),
	)
}

// publicGatewaySampler caps remote FE-initiated traces at 5% even if the browser sends flags=01.
func publicGatewaySampler() sdktrace.Sampler {
	return sdktrace.ParentBased(
		sdktrace.TraceIDRatioBased(0.05),
		sdktrace.WithRemoteParentSampled(sdktrace.TraceIDRatioBased(0.05)),
		sdktrace.WithRemoteParentNotSampled(sdktrace.NeverSample()),
	)
}
```

#### c. Tail Sampling & How the Collector Decides

Tail sampling defers the keep/drop decision to the OpenTelemetry Collector's `tail_sampling` processor until the trace finishes, allowing policies to inspect error codes, total latency, and span attributes across **all** services.

- **SDK Prerequisite**: Services must use `AlwaysSample` (or `ParentBased(AlwaysSample)`) so 100% of spans reach the collector; the collector cannot rescue spans already dropped at the head.
- **Step-by-Step Collector Decision Lifecycle**:
  1. **Trace-ID Buffering**: When the first span of a `trace_id` arrives, the `tail_sampling` processor creates an in-memory entry keyed by `trace_id` and starts a countdown timer of `decision_wait` (e.g., `30s`).
  2. **Span Accumulation**: Subsequent spans sharing that `trace_id` from all microservices are appended to the same buffer while the request completes.
  3. **Policy Evaluation (Logical OR)**: When `decision_wait` expires, the processor runs every configured policy against the buffered trace:
     - Top-level policies combine with **OR** semantics—if **any** policy returns `Sampled`, the entire trace is forwarded to exporters (e.g., Tempo). If none match, all buffered spans are dropped.
     - Common policy types: `status_code` (keep all `ERROR` spans), `latency` (keep traces exceeding `threshold_ms`), `probabilistic` (keep a baseline % of healthy traces), `string_attribute` (keep specific routes/tenants), `and` (require multiple conditions together), and `rate_limiting` (cap spans per second).
  4. **Decision Cache & Late-Arriving Spans**: After deciding, the collector stores the `trace_id` outcome in an LRU cache (`decision_cache.sampled_cache_size` / `non_sampled_cache_size`). If a slow span arrives **after** `decision_wait`:
     - Cached as **sampled**: forwarded immediately.
     - Cached as **not sampled**: dropped immediately.
     - Evicted from cache (if `num_traces` or cache sizes are too small): treated as a brand-new trace, which can produce partial traces.
  5. **Trace-ID-Aware Routing Across Multiple Replicas**: Because `tail_sampling` holds per-`trace_id` state in memory, a round-robin load balancer across multiple Gateway Collector replicas scatters spans of the same trace to different pods, causing incomplete evaluations and split decisions. Tier 1 agents (or a routing tier) **must** use the **`loadbalancing` exporter** with `routing_key: traceID` to consistently hash every span of a trace to the exact same Tier 2 Gateway replica.

##### Interaction

```mermaid
flowchart TD
    Svc["Services (AlwaysSample SDK)<br/>100% of Spans"] -->|"OTLP"| LB["Tier 1: loadbalancing Exporter<br/>(routing_key: traceID)"]
    LB -->|"Consistent Hash(trace_id)"| GW["Tier 2: Gateway Collector Replica<br/>(All spans for same trace_id land here)"]
    GW --> Buf["In-Memory Trace Buffer<br/>Wait decision_wait (e.g., 30s)"]
    Buf --> Eval{"Policy Engine (Logical OR)<br/>1. status_code == ERROR?<br/>2. latency > 2000ms?<br/>3. probabilistic 5%?"}
    Eval -->|"Any Policy Matches"| Keep["Export Complete Trace -> Tempo<br/>Cache trace_id = SAMPLED"]
    Eval -->|"No Policy Matches"| Drop["Discard Buffered Spans<br/>Cache trace_id = NOT_SAMPLED"]
```

```yaml
# --- Tier 1 (DaemonSet / Routing Collector) ---
# Consistently hashes trace_id so all spans of a trace hit the same Tier 2 Gateway pod.
exporters:
  loadbalancing:
    routing_key: traceID
    protocol:
      otlp:
        tls:
          insecure: true
    resolver:
      dns:
        hostname: otel-gateway-headless.observability.svc.cluster.local

---
# --- Tier 2 (Gateway Collector) ---
# Buffers traces for decision_wait, evaluates policies with OR semantics, and caches decisions.
processors:
  tail_sampling:
    decision_wait: 30s
    num_traces: 100000
    expected_new_traces_per_sec: 1000
    decision_cache:
      sampled_cache_size: 100000
      non_sampled_cache_size: 100000
    policies:
      # 1. Keep 100% of traces containing any ERROR span
      - name: errors-policy
        type: status_code
        status_code:
          status_codes: [ERROR]

      # 2. Keep 100% of slow traces exceeding 2000ms end-to-end duration
      - name: slow-traces-policy
        type: latency
        latency:
          threshold_ms: 2000

      # 3. Keep 100% of checkout POST requests for a specific VIP tenant (AND policy)
      - name: vip-checkout-policy
        type: and
        and:
          and_sub_policy:
            - name: checkout-route
              type: string_attribute
              string_attribute:
                key: http.route
                values: ["/api/v1/orders"]
            - name: vip-tier
              type: string_attribute
              string_attribute:
                key: tenant.tier
                values: ["enterprise"]

      # 4. Keep a 5% baseline sample of remaining healthy traffic
      - name: baseline-probabilistic
        type: probabilistic
        probabilistic:
          sampling_percentage: 5
```

> [!WARNING]
> **Set `decision_wait` Above Your p99 Trace Duration**: If a trace takes 45s end-to-end while `decision_wait` is `10s`, the collector evaluates the trace before downstream errors arrive and may drop a failing trace. Conversely, setting `decision_wait` too high multiplies collector RAM usage (`expected_new_traces_per_sec * decision_wait`).

---

### 4. Dimensional Metrics with OpenTelemetry and Prometheus

Low-cardinality aggregated counters and histograms track throughput, error ratios, and latency percentiles under the RED method.

- **The RED Method**:
  - **Rate**: Number of requests served per second (`http_requests_total`).
  - **Errors**: Number of failing requests per second (`http_requests_total{status=~"5.."}`).
  - **Duration**: Time taken per request, segmented into histogram buckets (`http_request_duration_seconds_bucket`).
- **OpenTelemetry Metric Instruments**:
  - **Counter**: Monotonically increasing sum (e.g., total requests, bytes sent).
  - **UpDownCounter**: Additive value that can increase or decrease (e.g., active workers, in-flight requests).
  - **Histogram**: Samples observations into pre-configured boundaries (e.g., 5ms, 10ms, 25ms, 100ms, 250ms, 1s) to compute p50, p95, and p99 percentiles without storing raw samples.
  - **Gauge**: Instantaneous non-additive snapshot value (e.g., temperature, memory usage percentage).

> [!WARNING]
> **Cardinality Explosion**: Never attach unbounded variables (such as `user_id`, `order_id`, `email`, or dynamic UUIDs) as metric labels. A table of $100{,}000$ unique user IDs with 5 endpoints and 4 HTTP status codes generates $2{,}000{,}000$ distinct timeseries, immediately crashing Prometheus or Mimir out of memory.

| Metric Type | Metric Name | Standard Labels | Metric Purpose |
| :--- | :--- | :--- | :--- |
| **Counter** | `http_requests_total` | `method`, `route`, `status_code` | Measures throughput and error ratios |
| **Histogram** | `http_request_duration_seconds` | `method`, `route`, `le` (bucket boundary) | Computes p50, p95, and p99 latency percentiles |
| **UpDownCounter** | `active_connections` | `protocol`, `remote_target` | Tracks concurrent resource utilization |
| **Gauge** | `jvm_memory_used_bytes` / `go_memstats_alloc_bytes` | `area`, `generation` | Reports point-in-time heap consumption |

#### a. OpenTelemetry Metrics Implementation in Go

This implementation sets up an in-process Prometheus exporter and registers standard RED instruments to monitor HTTP endpoints.

```go
package main

import (
	"context"
	"fmt"
	"log"
	"math/rand"
	"net/http"
	"strconv"
	"time"

	"github.com/prometheus/client_golang/prometheus/promhttp"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/exporters/prometheus"
	otelmetric "go.opentelemetry.io/otel/metric"
	sdkmetric "go.opentelemetry.io/otel/sdk/metric"
)

// MetricsMiddleware holds RED metric instruments for HTTP monitoring.
type MetricsMiddleware struct {
	requestCounter  otelmetric.Int64Counter
	latencyDuration otelmetric.Float64Histogram
}

// initMetrics configures the Prometheus exporter and registers RED instruments.
func initMetrics() (*MetricsMiddleware, error) {
	// 1. Initialize OpenTelemetry Prometheus exporter (bridges OTel SDK -> Prom pull registry)
	exporter, err := prometheus.New()
	if err != nil {
		return nil, fmt.Errorf("failed to create prometheus exporter: %w", err)
	}

	// 2. Build MeterProvider bound to the Prometheus metric reader
	meterProvider := sdkmetric.NewMeterProvider(
		sdkmetric.WithReader(exporter),
	)

	// 3. Acquire named Meter (Instrumentation Scope):
	// Identifies the package/subsystem emitting metrics (conventionally the Go package path).
	// Stamped as 'otel.scope.name' metadata to distinguish library vs application metrics.
	meter := meterProvider.Meter("http-service-metrics")

	// 4. Register RED 'Rate' & 'Errors' instrument: Monotonically increasing counter
	counter, err := meter.Int64Counter(
		"http_requests_total",
		otelmetric.WithDescription("Total number of HTTP requests processed"),
		otelmetric.WithUnit("{request}"),
	)
	if err != nil {
		return nil, err
	}

	// 5. Register RED 'Duration' instrument: Latency histogram with explicit bucket boundaries
	// Pre-allocated boundaries compute p50/p95/p99 without unboundedly storing raw request durations
	histogram, err := meter.Float64Histogram(
		"http_request_duration_seconds",
		otelmetric.WithDescription("HTTP request duration in seconds"),
		otelmetric.WithUnit("s"),
		otelmetric.WithExplicitBucketBoundaries(0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5),
	)
	if err != nil {
		return nil, err
	}

	return &MetricsMiddleware{
		requestCounter:  counter,
		latencyDuration: histogram,
	}, nil
}

// WrapHandler wraps an http.HandlerFunc to record request count and duration per route.
func (m *MetricsMiddleware) WrapHandler(route string, next http.HandlerFunc) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		// [Operation Step 1: Start Latency Timer]
		start := time.Now()
		rw := &statusResponseWriter{ResponseWriter: w, statusCode: http.StatusOK}

		// [Operation Step 2: Execute Downstream Handler]
		next(rw, r)

		// [Operation Step 3: Measure Elapsed Duration]
		duration := time.Since(start).Seconds()

		// [Operation Step 4: Formulate Low-Cardinality Dimensional Labels]
		// Strictly bounded: method, route pattern (not raw URL with dynamic IDs), and status code
		attrs := []attribute.KeyValue{
			attribute.String("method", r.Method),
			attribute.String("route", route),
			attribute.String("status_code", strconv.Itoa(rw.statusCode)),
		}

		// [Operation Step 5: Record RED Metric Observations]
		// Passing r.Context() allows the SDK to attach an active trace_id as an Exemplar to histogram buckets
		m.requestCounter.Add(r.Context(), 1, otelmetric.WithAttributes(attrs...))
		m.latencyDuration.Record(r.Context(), duration, otelmetric.WithAttributes(attrs...))
	}
}

// statusResponseWriter intercepts WriteHeader to record the actual HTTP status code.
type statusResponseWriter struct {
	http.ResponseWriter
	statusCode int
}

func (rw *statusResponseWriter) WriteHeader(code int) {
	rw.statusCode = code
	rw.ResponseWriter.WriteHeader(code)
}

func apiHandler(w http.ResponseWriter, r *http.Request) {
	time.Sleep(time.Duration(10+rand.Intn(40)) * time.Millisecond)
	w.WriteHeader(http.StatusOK)
	w.Write([]byte(`{"status":"ok"}`))
}

func main() {
	metrics, err := initMetrics()
	if err != nil {
		log.Fatalf("failed to init metrics: %v", err)
	}

	mux := http.NewServeMux()
	mux.HandleFunc("/api/v1/resource", metrics.WrapHandler("/api/v1/resource", apiHandler))

	// Expose Prometheus scrapable endpoint on /metrics
	mux.Handle("/metrics", promhttp.Handler())

	log.Println("Metrics server listening on :8081 (scrape /metrics)")
	// http.ListenAndServe(":8081", mux)
}
```

---

### 5. Structured Logging & Ingestion with Grafana Loki in Go

Loki does not build an inverted full-text index across message bodies; it indexes low-cardinality metadata labels to identify log streams and parses structured payloads dynamically at query time.

- **Unindexed Log Payloads**:
  - The log message body and structured JSON fields are **not indexed at ingestion time**.
  - Unlike Elasticsearch/OpenSearch (which tokenizes all fields into inverted index posting lists), Loki treats payloads as raw, unindexed byte streams.
  - Payloads are compressed into chunks (using Snappy or Gzip) and saved directly into object storage (AWS S3, Google Cloud Storage, or MinIO). This minimizes RAM usage, slashes storage costs by 5x–10x, and ensures high ingestion throughput.
- **Loki 3.0+ Structured Metadata**:
  - In Loki 3.0+, a feature called **Structured Metadata** allows attaching high-cardinality keys (like `trace_id`, `span_id`, or `user_id`) directly to a log line without creating new streams or indexing them.
  - Structured metadata is stored alongside compressed chunk lines, enabling instant filtering in LogQL without expensive JSON deserialization and without the catastrophic memory cost of stream label explosions.
#### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor User as "Grafana / User"
    participant QF as "Loki Query Frontend"
    participant TSDB as "TSDB Index"
    participant S3 as "Object Storage (S3 / GCS)"
    participant Q as "Parallel Querier Workers"

    User ->> QF: LogQL: {app="orders"} |= "timeout" | json | duration > 500ms
    QF ->> TSDB: 1. Lookup chunks by stream labels & time range
    TSDB -->> QF: Return matching chunk references
    QF ->> Q: 2. Shard & distribute chunks (Scatter)
    Q ->> S3: 3. Stream compressed chunks into RAM
    S3 -->> Q: Return Snappy compressed chunks
    Q ->> Q: 4a. Decompress Snappy chunks in RAM
    Q ->> Q: 4b. Line Filter: |= "timeout" (drops ~99%)
    Q ->> Q: 4c. JSON Parser & Label Filter (| duration > 500ms)
    Q -->> QF: 5. Return filtered matching log records (Gather)
    QF ->> QF: 6. Deduplicate & sort chronologically
    QF -->> User: 7. Stream final log results
```

- **Query Execution Key Points**:
  - **Index Lookup**: Stream selectors (`{app="orders"}`) resolve chunk locations in the TSDB index without touching raw log bodies.
  - **Parallel Sharding**: Query Frontend splits the chunk list across Querier workers, decompressing Snappy chunks in RAM on the fly.
  - **Filter Ordering**: Always put raw substring filters (`|= "text"`) before parsers (`| json`); `bytes.Contains` discards ~99% of lines before CPU-heavy JSON parsing runs.
  - **Gather & Stream**: The Query Frontend deduplicates, chronologically sorts, and streams the surviving records back to Grafana.
- **Trace Context Extraction (`trace_id` & `span_id`)**:
  - To bridge logs and traces, the active trace ID and span ID must be extracted from `context.Context` and appended to the JSON log payload or Structured Metadata.
  - In Grafana, configuring a **Derived Field** or data link on `trace_id` enables a one-click transition from any log line directly to the full distributed trace waterfall in Tempo.
- **The LogQL Query Language**:
  - Stream Selector: `{app="order-service", env="prod"}`
  - Line Filter: `|= "error"` or `!= "healthcheck"`
  - Parser Expression: `| json | duration > 200ms`
  - Range Vector Aggregation: `rate({app="order-service"} |= "connection refused" [5m])`

| Aspect | Grafana Loki | Elasticsearch / OpenSearch |
| :--- | :--- | :--- |
| **Index Mechanism** | Indexes only stream label sets; zero indexing on log payload | Inverted index across all parsed tokens in every field |
| **Memory & Storage Footprint** | Small index footprint; raw logs compressed 5x–10x in object storage | Large index footprint (often exceeds raw data volume) |
| **Write Throughput** | Very high; append-only streaming chunks | Moderate; inverted index mutations require CPU and IOPS |
| **High-Cardinality Fields** | Attached to JSON payload or Loki 3.0+ Structured Metadata (unindexed) | Tokenized into global inverted index posting lists |
| **Trace Correlation** | Fast lookup via stream labels + `trace_id` regex, JSON filter, or structured metadata | Fast lookup via indexed `trace_id` term query |

> [!IMPORTANT]
> **Configuring Stream Labels, Structured Metadata, and JSON Payload Fields**:
> - **Stream Labels (Indexed in TSDB)**: Added via process-level **Resource Attributes** at startup (e.g., `semconv.ServiceNameKey.String("order-service")`, `attribute.String("environment", "production")`) or agent static configs. *Must strictly be low-cardinality*; adding dynamic request IDs (`trace_id`, `user_id`) as stream labels creates millions of streams and crashes Loki ingester memory.
> - **Structured Metadata (Loki 3.0+, Native Key-Values)**: Added as per-record attributes via `record.AddAttrs(...)` in Go `slog` or OTel Log Record attributes. When shipped via the OTel Collector `otlphttp/loki` exporter, high-cardinality keys are stored alongside chunk lines without creating new streams, queryable directly in LogQL without parsers (`{app="orders"} | trace_id = "..."`).
> - **JSON Payload Fields (Unindexed Body String)**: Added as standard log attributes formatted by `slog.NewJSONHandler`. Keys are serialized directly into the raw log message body string, queryable dynamically at search time using LogQL's JSON parser (`{app="orders"} | json | user_id = "..."`).

#### a. Context-Aware Structured Logging with `log/slog` in Go

This example implements a custom `slog.Handler` that automatically inspects `context.Context` for active OpenTelemetry spans, appending `trace_id` and `span_id` as top-level structured fields without polluting stream labels.

```go
package main

import (
	"context"
	"log/slog"
	"os"

	"go.opentelemetry.io/otel/trace"
)

// OTelContextHandler wraps an existing slog.Handler to automatically inject active TraceID & SpanID.
type OTelContextHandler struct {
	slog.Handler
}

// NewOTelContextHandler constructs a trace-enriching slog handler decorator.
func NewOTelContextHandler(next slog.Handler) *OTelContextHandler {
	return &OTelContextHandler{Handler: next}
}

// Handle intercepts log records, inspects context.Context for an active span, and enriches log fields.
func (h *OTelContextHandler) Handle(ctx context.Context, record slog.Record) error {
	// [Operation Step 1: Extract Active Span from Context]
	span := trace.SpanFromContext(ctx)

	// [Operation Step 2: Validate Span & Extract W3C Trace Identifiers]
	if span.SpanContext().IsValid() {
		sc := span.SpanContext()

		// [Operation Step 3: Inject Trace Identifiers into JSON Payload / Structured Metadata]
		// In Loki 3.0+, these fields map directly to Structured Metadata or top-level JSON fields (NOT stream labels).
		// This avoids Loki stream cardinality explosions while allowing zero-parsing filtering in LogQL
		// (e.g., | trace_id = "...") and one-click trace jumps in Grafana.
		record.AddAttrs(
			slog.String("trace_id", sc.TraceID().String()),
			slog.String("span_id", sc.SpanID().String()),
			slog.Bool("trace_sampled", sc.IsSampled()),
		)
	}

	// [Operation Step 4: Delegate to Base Formatter]
	// Passes enriched record down to the underlying JSON/Text handler
	return h.Handler.Handle(ctx, record)
}

func (h *OTelContextHandler) WithAttrs(attrs []slog.Attr) slog.Handler {
	return &OTelContextHandler{Handler: h.Handler.WithAttrs(attrs)}
}

func (h *OTelContextHandler) WithGroup(name string) slog.Handler {
	return &OTelContextHandler{Handler: h.Handler.WithGroup(name)}
}

// initLogger constructs a production JSON logger with the OTelContextHandler decorator.
func initLogger() *slog.Logger {
	baseHandler := slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
		Level: slog.LevelInfo,
	})
	otelHandler := NewOTelContextHandler(baseHandler)
	return slog.New(otelHandler)
}

func main() {
	logger := initLogger()

	// 1. Startup Log (No active trace context):
	// Emits standard JSON log payload without trace identifiers.
	logger.Info("application starting up", slog.String("version", "1.4.0"))
	// Output:
	// {"time":"2026-11-12T00:00:00Z","level":"INFO","msg":"application starting up","version":"1.4.0"}

	// 2. Simulate Active Request Context carrying W3C traceparent (e.g., extracted from HTTP header):
	traceID, _ := trace.TraceIDFromHex("4bf92f3577b34da6a3ce929d0e0e4736")
	spanID, _ := trace.SpanIDFromHex("00f067aa0ba902b7")
	sc := trace.NewSpanContext(trace.SpanContextConfig{
		TraceID:    traceID,
		SpanID:     spanID,
		TraceFlags: trace.FlagsSampled,
	})
	ctx := trace.ContextWithRemoteSpanContext(context.Background(), sc)

	// 3. Request-Scoped Log (With active trace context):
	// OTelContextHandler automatically injects trace_id and span_id matching Grafana Tempo waterfall spans.
	logger.ErrorContext(ctx, "database transaction failed",
		slog.String("component", "order_processor"),
		slog.Int("retry_count", 3),
	)
	// Output:
	// {"time":"2026-11-12T00:00:00Z","level":"ERROR","msg":"database transaction failed","component":"order_processor","retry_count":3,"trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","span_id":"00f067aa0ba902b7","trace_sampled":true}
}
```

---

### 6. OpenTelemetry Collector & Unified Observability Pipeline

The OpenTelemetry Collector standardizes data ingestion, batching, scrubbing, and multi-destination dispatching outside application runtimes.

- **Collector Architecture Components**:
  - **Receivers (Push/Pull)**: Ingest telemetry using OTLP (gRPC on port `4317`, HTTP on port `4318`), Prometheus scraping, or Jaeger formats.
  - **Processors (Transform & Protect)**:
    - `memory_limiter`: Drops or backpressures data when host RAM hits configured thresholds.
    - `batch`: Flushes data in batches (e.g., every 5s or 8192 items) to minimize network IOPS.
    - `tail_sampling`: Samples traces intelligently after spans complete.
    - `transform` (OTTL): Mutates or redacts PII before telemetry leaves infrastructure.
  - **Exporters (Egress)**: Ships data to Prometheus/Mimir (metrics), Grafana Tempo (traces), and Grafana Loki (logs).
  - **Connectors (`spanmetrics`)**: Bridges signals within the collector to automatically derive RED metric timeseries from incoming distributed trace spans.
    - **Eliminates Double Instrumentation**: Removes the redundancy of writing both tracing (`tracer.Start`) and metric recording (`counter.Add`, `histogram.Record`) in application handlers.
    - **Inherent RED Data**: Every span inherently contains rate (event count), errors (`status.code == Error` or `http.status_code`), and duration (`end_time - start_time`).
    - **Bounded Cardinality on Duration**: Duration is recorded as a numerical observation incrementing pre-configured histogram bucket counters (`le="100ms"`), never as a metric label. The timeseries count remains strictly constant regardless of traffic volume (danger only exists if high-cardinality attributes like `user_id` are configured as connector `dimensions`).
      ```text
      # Fixed bucket boundaries configured in spanmetrics:
      # buckets: [5ms, 10ms, 25ms, 50ms, 100ms, 250ms, 500ms, 1s, 2.5s]

      Request A takes 23.4ms  --> increments bucket {le="25ms"}
      Request B takes 84.1ms  --> increments bucket {le="100ms"}
      Request C takes 104.9ms --> increments bucket {le="250ms"}
      ```
    - **Guaranteed Metric-Trace Parity**: Metrics and traces never diverge on request counts or latency percentiles since metrics are computed directly from spans.
    - **Powers Automated APM**: Supplies Prometheus RED timeseries used by Grafana Application Observability and service dependency maps.

#### Interaction

```mermaid
flowchart TD
    subgraph Applications ["Application Cluster"]
        App1["Go Service A (OTel SDK)"]
        App2["Go Service B (OTel SDK)"]
    end

    subgraph Collector ["OpenTelemetry Collector Pipeline"]
        Recv["Receivers<br/><code>otlp (grpc:4317, http:4318)</code>"]
        Proc["Processors<br/><code>memory_limiter, batch, transform</code>"]
        Conn["SpanMetrics Connector<br/>(Derives RED metrics from Spans)"]
        ExpTraces["Traces Exporter<br/><code>otlp/tempo</code>"]
        ExpMetrics["Metrics Exporter<br/><code>prometheus / otlp</code>"]
        ExpLogs["Logs Exporter<br/><code>otlphttp/loki</code>"]

        Recv --> Proc
        Proc --> Conn
        Conn --> ExpMetrics
        Proc --> ExpTraces
        Proc --> ExpMetrics
        Proc --> ExpLogs
    end

    subgraph StorageBackends ["Observability Storage Layer"]
        Tempo[("Grafana Tempo<br/>(Trace Object Storage)")]
        Prom[("Prometheus / Mimir<br/>(Metrics TSDB)")]
        Loki[("Grafana Loki<br/>(Log Stream Chunks)")]
    end

    App1 -->|"OTLP (Traces, Metrics, Logs)"| Recv
    App2 -->|"OTLP (Traces, Metrics, Logs)"| Recv
    ExpTraces --> Tempo
    ExpMetrics --> Prom
    ExpLogs --> Loki

    style Collector fill:#f0f5ff,stroke:#2f54eb,stroke-width:1.5px
    style Applications fill:#f6ffed,stroke:#52c41a,stroke-width:1.5px
    style StorageBackends fill:#fff7e6,stroke:#fa8c16,stroke-width:1.5px
```

#### a. OpenTelemetry Collector Pipeline Configuration

The following production `otel-collector-config.yaml` configures unified OTLP receivers, a batch processor, a memory limiter, and exporters forwarding to Grafana Tempo, Prometheus, and Grafana Loki.

```yaml
# 1. Receivers: Ingest telemetry from Go services using the standard OpenTelemetry Protocol (OTLP)
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317 # Default high-performance binary gRPC listener
      http:
        endpoint: 0.0.0.0:4318 # HTTP/JSON listener for web clients & firewalled environments

# 2. Processors: Transform, buffer, and protect collector nodes from overload
processors:
  # Memory Limiter: Primary defense against OOM crashes; backpressures receivers at 75% memory
  memory_limiter:
    check_interval: 1s
    limit_percentage: 75
    spike_limit_percentage: 20

  # Batch Processor: Batches spans, metrics, and logs to optimize compression and network throughput
  batch:
    send_batch_size: 8192
    timeout: 5s

# 3. Connectors: Internal pipes bridging distinct telemetry signals
connectors:
  # SpanMetrics: Automatically extracts RED metrics (rate, error, duration) from incoming trace spans
  spanmetrics:
    histogram:
      explicit:
        # Bounded cardinality: Duration is recorded as values sorted into fixed buckets, not labels
        buckets: [5ms, 10ms, 25ms, 50ms, 100ms, 250ms, 500ms, 1s, 2.5s]
    dimensions:
      # Strictly bounded low-cardinality labels (never add user_id, order_id, or dynamic UUIDs)
      - name: http.status_code
      - name: http.route

# 4. Exporters: Dispatch processed telemetry to dedicated storage engines
exporters:
  # Traces: Sent to Grafana Tempo object storage
  otlp/tempo:
    endpoint: tempo:4317
    tls:
      insecure: true

  # Metrics: Exposes a pull endpoint scraped by Prometheus on port 8889
  prometheus:
    endpoint: 0.0.0.0:8889
    namespace: otel

  # Logs: Ships structured JSON logs to Grafana Loki via the OTLP HTTP ingestion endpoint
  otlphttp/loki:
    endpoint: http://loki:3100/otlp
    tls:
      insecure: true

# 5. Service Pipelines: Connects Receivers -> Processors -> Exporters per signal
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp/tempo, spanmetrics] # spanmetrics connector extracts RED metrics here
    metrics:
      receivers: [otlp, spanmetrics]       # Ingests both direct OTel metrics and derived spanmetrics
      processors: [memory_limiter, batch]
      exporters: [prometheus]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlphttp/loki]
```

#### b. Production Deployment Topology: 2-Tier Hybrid Architecture

In production Kubernetes clusters, running a collector sidecar inside every application pod introduces substantial resource waste (e.g., 500 application pods = 500 separate collector instances consuming memory). Conversely, relying solely on a remote gateway forces applications to transmit unbatched telemetry across the cluster network.

The industry-standard solution is the **2-Tier Hybrid Architecture**, combining a **Node DaemonSet** agent tier with a **Centralized Gateway** tier.

| Deployment Pattern | Placement | Primary Role | Pros | Cons |
| :--- | :--- | :--- | :--- | :--- |
| **Sidecar** | Inside application Pod | Isolated single-service proxy | Zero network hop (`localhost`); ideal for serverless / AWS Fargate | High RAM multiplication across many pods |
| **DaemonSet (Tier 1)** | 1 per Kubernetes Node | Local host collector | Extremely resource-efficient (1 agent per node); enriches with k8s metadata | Cannot execute cluster-wide tail sampling |
| **Gateway (Tier 2)** | Scalable standalone Deployment | Centralized pipeline processor | Centralized tail-based sampling, spanmetrics, and secret management | Telemetry traverses cluster network |
| **2-Tier Hybrid** | **DaemonSet + Gateway** | End-to-end telemetry pipeline | Lowest app latency, minimal RAM footprint, and full cluster-wide processing | Requires managing two collector configurations |

##### Architecture Flow

```mermaid
flowchart TD
    subgraph Node1 ["Kubernetes Node 1"]
        AppA1["App Pod A"]
        AppB1["App Pod B"]
        Agent1["Node Agent (DaemonSet)<br/>• Node multi-pod batching & memory limiter<br/>• Attaches k8s pod/node metadata"]
        AppA1 -->|"Async Batched OTLP (hostIP:4317)"| Agent1
        AppB1 -->|"Async Batched OTLP (hostIP:4317)"| Agent1
    end

    subgraph Node2 ["Kubernetes Node 2"]
        AppA2["App Pod A"]
        AppC1["App Pod C"]
        Agent2["Node Agent (DaemonSet)<br/>• Node multi-pod batching & memory limiter<br/>• Attaches k8s pod/node metadata"]
        AppA2 -->|"Async Batched OTLP (hostIP:4317)"| Agent2
        AppC1 -->|"Async Batched OTLP (hostIP:4317)"| Agent2
    end

    subgraph GatewayTier ["Centralized Gateway Cluster (Deployment Behind Service)"]
        GW["Collector Gateway Replicas<br/>• Cluster-wide Tail-based Sampling<br/>• SpanMetrics RED Derivation<br/>• PII Redaction & Scrubbing"]
    end

    subgraph StorageBackends ["Storage Layer"]
        Tempo[("Grafana Tempo (Traces)")]
        Prom[("Prometheus / Mimir (Metrics)")]
        Loki[("Grafana Loki (Logs)")]
    end

    Agent1 -->|"Trace-ID Load-Balanced OTLP (gRPC)"| GW
    Agent2 -->|"Trace-ID Load-Balanced OTLP (gRPC)"| GW
    GW --> Tempo
    GW --> Prom
    GW --> Loki

    style Node1 fill:#f6ffed,stroke:#52c41a,stroke-width:1.5px
    style Node2 fill:#f6ffed,stroke:#52c41a,stroke-width:1.5px
    style GatewayTier fill:#f0f5ff,stroke:#2f54eb,stroke-width:1.5px
    style StorageBackends fill:#fff7e6,stroke:#fa8c16,stroke-width:1.5px
```

- **Tier 1 (DaemonSet Agent)**:
  - **Zero-Latency Ingestion via SDK Batching**: Telemetry is **always sent via batching**. Inside the application pod, the OpenTelemetry SDK enqueues finished spans, metrics, and logs into an in-memory ring buffer (e.g., `sdktrace.WithBatcher`). Application request handlers never block on telemetry I/O (0 ms hot-path overhead). A background SDK worker asynchronously flushes batches over a persistent local gRPC stream to `status.hostIP:4317` on the node.
  - **Local Metadata Enrichment**: Uses the `k8sattributes` processor to query local kubelet endpoints and attach `k8s.pod.name`, `k8s.namespace.name`, and `k8s.node.name` to telemetry without requiring pods to know their own metadata.
  - **Node-Level Multi-Pod Re-Batching & Trace-ID Routing**: The DaemonSet aggregates batched streams across *all* pods sharing the node, applies memory limiters, and forwards traces via the `loadbalancing` exporter (`routing_key: traceID`) so every span of the same trace hits the same Tier 2 Gateway replica (required for tail sampling; see Section 3c).
- **Tier 2 (Gateway Deployment)**:
  - **Cluster-Wide Tail-Based Sampling**: Buffers all spans of a distributed trace across multiple nodes for `decision_wait`, evaluates policies with OR semantics, and preserves 100% of errors and high-latency requests while discarding redundant 200 OK traces (see Section 3c).
  - **Centralized Metrics & Scrubbing**: Computes `spanmetrics` and scrubs sensitive PII/tokens before data leaves infrastructure.
  - **Secure Egress**: Consolidates storage credentials and network egress firewalls to a single managed pool of replicas.
