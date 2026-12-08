# Protocol Buffers & Buf: Schema Design, Wire Format & Toolchain Guide

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 7, 2026                |
| Last Updated  | Dec 7, 2026                |

## References

- [Protocol Buffers Documentation](https://protobuf.dev/overview/): Official Proto3, Editions, language guides, and style guide
- [Protocol Buffers Encoding Specification](https://protobuf.dev/programming-guides/encoding/): Binary wire format, varints, ZigZag encoding, and tag layout
- [Protobuf Go APIv2 (`google.golang.org/protobuf`)](https://pkg.go.dev/google.golang.org/protobuf): Go runtime, `proto.Marshal`, `protojson`, and `protoreflect`
- [Buf Documentation](https://buf.build/docs/): Modern Protobuf CLI, `buf.yaml` v2, `buf.gen.yaml`, linting, breaking change detection, and BSR
- [grpc.md](./grpc.md): Companion guide to gRPC architecture, HTTP/2 framing, Go server/client implementation, and interceptors
- [text_encoding_and_data.md](../../lang/go/text_encoding_and_data.md): Go encoding/serialization patterns for JSON and structured data
- [kafka.md](./kafka.md): Schema-driven event serialization and backward compatibility in event streaming

## Description

**Protocol Buffers (Protobuf)** is a language-neutral, platform-neutral **binary serialization format and Interface Definition Language (IDL)** designed for compact payloads, fast parsing, and safe schema evolution across services. **Buf** is the modern Protobuf toolchain that replaces brittle `protoc` invocations with declarative configuration (`buf.yaml`, `buf.gen.yaml`), automated linting, breaking-change detection, and a dependency registry (BSR).

## Concepts

### 1. Schema Definition (`.proto` Files, Proto3 & Editions)

Protobuf defines strongly typed data contracts (`message`, `enum`, `service`) in `.proto` files that compile into native structs and stubs for Go, Rust, Java, Python, TypeScript, and C++.

- **Core Building Blocks**:
  - **`package`**: Namespaces symbols across `.proto` files to prevent collisions (e.g., `package orders.v1;`). Always include a major version suffix (`v1`, `v2`).
  - **`message`**: Structured record composed of numbered fields. Every field has a type, name, and unique **field number** (used on the wire instead of the field name).
  - **`enum`**: Named 32-bit integers. Proto3 requires the first enum value to be `0` (`*_UNSPECIFIED`) so zero-initialized fields are explicitly distinguishable from valid values.
  - **`repeated`**: Ordered list of zero or more elements (maps to Go slices `[]T`).
  - **`map<K, V>`**: Key-value map (`K` can be any integral or `string` type; cannot be `float`, `double`, `bytes`, `enum`, or `message`). Encoded on the wire as a repeated key-value entry message.
  - **`oneof`**: Discriminated union where at most one field is set at a time; setting a new member clears the previous one.
- **Proto3 vs. Protobuf Editions**:
  - **Proto3** (`syntax = "proto3";`): Widely deployed standard with implicit field presence by default and packed repeated scalars.
  - **Protobuf Editions** (`edition = "2023";` / `edition = "2024";`): Unifies proto2 and proto3 by replacing monolithic syntax versions with granular, overridable `features.*` options (e.g., `features.field_presence = EXPLICIT`).
- **Well-Known Types (WKTs)**: Standard Google messages in `google/protobuf/*.proto` so teams do not reinvent common primitives:
  - `google.protobuf.Timestamp` / `Duration`: Nanosecond-precision instants and intervals (convert in Go via `timestamppb.New(t)` / `durationpb.New(d)`).
  - `google.protobuf.FieldMask`: Explicit list of field paths for partial `PATCH`/`Update` RPCs.
  - `google.protobuf.Empty`: Explicit empty request or response.
  - `google.protobuf.Any` / `Struct`: Dynamic typed payloads (`type_url` + serialized bytes) and arbitrary JSON-like trees.

```protobuf
syntax = "proto3";

package orders.v1;

import "google/protobuf/timestamp.proto";

enum OrderStatus {
  ORDER_STATUS_UNSPECIFIED = 0;
  ORDER_STATUS_PENDING = 1;
  ORDER_STATUS_PAID = 2;
  ORDER_STATUS_CANCELLED = 3;
}

message OrderItem {
  string sku = 1;
  uint32 quantity = 2;
  int64 unit_price_cents = 3;
}

message Order {
  string id = 1;
  string customer_id = 2;
  OrderStatus status = 3;
  repeated OrderItem items = 4;
  map<string, string> metadata = 5;

  // Explicit presence distinguishes "unset" from empty string ""
  optional string coupon_code = 6;

  // Exactly one payment method can be populated
  oneof payment_method {
    string card_token = 7;
    string bank_account_id = 8;
  }

  google.protobuf.Timestamp created_at = 9;

  // Prevent future reuse of deleted fields
  reserved 10, 11;
  reserved "legacy_discount";
}
```

---

### 2. Binary Wire Format: Tags, Varints & ZigZag Encoding

Protobuf achieves 3x–10x smaller payloads and faster parsing than JSON by omitting field names on the wire and encoding each field as a `(tag, value)` pair.

- **Tag Encoding**:
  - Every field starts with a **tag** computed as `tag = (field_number << 3) | wire_type`, encoded as a **Base-128 Varint**.
  - Field numbers `1..15` fit in a **single byte** (3 bits for wire type + 4 bits for field number + 1 continuation bit). Reserve `1..15` for the most frequently populated fields.
  - Field numbers `16..2047` take 2 bytes. Maximum field number is `536,870,911` ($2^{29} - 1$); `19000..19999` are reserved by the Protobuf implementation.
- **Wire Types**:

| Wire Type | Name     | Meaning / Payload Layout                                       | Protobuf Types                                                       |
| :-------- | :------- | :------------------------------------------------------------- | :------------------------------------------------------------------- |
| `0`       | `VARINT` | Variable-length Base-128 integer (1–10 bytes)                  | `int32`, `int64`, `uint32`, `uint64`, `sint32`, `sint64`, `bool`, `enum` |
| `1`       | `I64`    | Fixed 8-byte little-endian value                               | `fixed64`, `sfixed64`, `double`                                      |
| `2`       | `LEN`    | Varint byte length followed by raw bytes                       | `string`, `bytes`, embedded `message`, packed `repeated` scalars     |
| `5`       | `I32`    | Fixed 4-byte little-endian value                               | `fixed32`, `sfixed32`, `float`                                       |

> [!NOTE]
> Wire types `3` (`SGROUP`) and `4` (`EGROUP`) are deprecated proto2 group delimiters and should not be used in new schemas.

- **Base-128 Varint**:
  - Each byte uses its lower 7 bits for payload data and its most significant bit (MSB) as a **continuation flag** (`1` = more bytes follow, `0` = final byte), stored least-significant group first.
  - Example: `300` (`0b100101100`) splits into 7-bit groups `0000010` and `0101100`, encoded as `10101100 00000010` (`0xAC 0x02`).
- **Signed Integers & ZigZag (`int32` vs. `sint32` vs. `sfixed32`)**:
  - `int32` / `int64` encode negative numbers as **64-bit two's complement**, which always consumes **10 bytes** on the wire even for `-1`.
  - `sint32` / `sint64` apply **ZigZag encoding** before varint encoding (`0 -> 0`, `-1 -> 1`, `1 -> 2`, `-2 -> 3`, formula `(n << 1) ^ (n >> 31)` for 32-bit), so small negative numbers take only **1 byte**.
  - `fixed32` / `fixed64` (and `sfixed32` / `sfixed64`) skip varint overhead and are more compact than varints when values are frequently large (e.g., hashes, timestamps, values $> 2^{28}$ for 32-bit or $> 2^{56}$ for 64-bit).

| Integer Type        | Wire Type | Wire Size for `-1` | Wire Size for `100` | Best Use Case                                      |
| :------------------ | :-------- | :----------------- | :------------------ | :------------------------------------------------- |
| `int32` / `int64`   | `VARINT`  | 10 bytes           | 1 byte              | Non-negative or rarely negative counts/IDs         |
| `sint32` / `sint64` | `VARINT`  | 1 byte             | 2 bytes             | Signed deltas, coordinates, frequently negative    |
| `uint32` / `uint64` | `VARINT`  | N/A (unsigned)     | 1 byte              | Always non-negative counters, quantities           |
| `fixed64` / `sfixed64` | `I64`  | 8 bytes            | 8 bytes             | Uniformly distributed 64-bit values, hashes, IDs   |

- **Why Protobuf Is Not Self-Describing**:
  - The wire format contains **no field names and no exact scalar types**—only field numbers and wire types (`0`, `1`, `2`, `5`). Both sender and receiver must share compatible `.proto` schemas to decode bytes into meaningful fields.

---

### 3. Field Presence & Schema Evolution Rules

Safe schema evolution lets servers and clients deploy independently without breaking in-flight RPCs or stored payloads.

- **Implicit vs. Explicit Field Presence (Proto3)**:
  - **Implicit Presence (Default for Proto3 Scalars)**: Zero values (`0`, `""`, `false`, enum `0`) are **omitted from the wire**. Receivers cannot tell whether a field was omitted or explicitly set to `0`/`""`.
  - **Explicit Presence (`optional`, `message`, `oneof`)**: Tracks whether a field was explicitly set. In Go, `optional string coupon_code` generates `*string` (pointer) instead of `string`, allowing `nil` (unset) vs `""` (explicitly empty).
  - **Message Fields**: Always have explicit presence (pointers in Go).
- **Safe vs. Breaking Schema Changes**:

| Change                                               | Binary Wire Compatible? | JSON (`protojson`) Compatible? | Notes                                                                 |
| :--------------------------------------------------- | :---------------------- | :----------------------------- | :-------------------------------------------------------------------- |
| Add a new field with a brand-new field number        | Yes                     | Yes                            | Old readers preserve unknown fields; new readers see default value    |
| Rename a field (keeping same number and type)        | Yes                     | **No**                         | Wire uses field number; JSON uses field name (`json_name`)            |
| Delete a field and mark number/name `reserved`       | Yes                     | Yes                            | Prevents accidental reuse by future engineers                         |
| Reuse a deleted field number with a different type   | **No**                  | **No**                         | Corrupts historical data and breaks older clients                     |
| Change `int32` ↔ `int64` ↔ `uint32` ↔ `uint64`       | Partially               | Partially                      | Same `VARINT` wire type, but values may truncate or wrap sign         |
| Change `int32` ↔ `sint32`                            | **No**                  | Yes                            | Both are `VARINT`, but ZigZag decoding produces wrong numbers         |
| Change `string` ↔ `bytes`                            | Only if valid UTF-8     | **No**                         | Both are `LEN`, but `bytes` is Base64-encoded in JSON                 |
| Move a field into or out of a `oneof`                | **No** (generally)      | Partially                      | Can break generated Go types and presence semantics                   |

> [!WARNING]
> **Always `reserved` Deleted Field Numbers and Names**: If you remove field `10` without `reserved 10;`, a future developer may assign `10` to a different type—causing silent data corruption when decoding old messages or talking to unupgraded clients.

---

### 4. Go Protobuf Runtime (`google.golang.org/protobuf`)

Go uses **Protobuf APIv2** (`google.golang.org/protobuf`), which separates message definitions (`*.pb.go` from `protoc-gen-go`) from gRPC service stubs (`*_grpc.pb.go` from `protoc-gen-go-grpc`).

- **Key Packages**:
  - `google.golang.org/protobuf/proto`: Binary `Marshal`, `Unmarshal`, `Clone`, `Equal`, `Merge`, and pointer helpers (`proto.String`, `proto.Int64`, `proto.Bool`).
  - `google.golang.org/protobuf/encoding/protojson`: Canonical Protobuf-to-JSON mapping (respects `oneof`, `Timestamp` RFC 3339 formatting, `int64` string quoting, `EmitUnpopulated`).
  - `google.golang.org/protobuf/types/known/timestamppb`: Constructors and `.AsTime()` conversions for `google.protobuf.Timestamp`.
- **Gotchas in Go**:
  - **Never copy Protobuf structs by value**: Generated structs embed `protoimpl.MessageState` and an internal mutex/cache (`sync.Mutex` / atomic state). Passing by value triggers `go vet` lock-copy warnings and breaks concurrency safety; always pass `*pb.Order` or use `proto.Clone(msg)`.
  - **Never use `encoding/json` on Protobuf structs**: Standard `encoding/json` mishandles `oneof` wrapper types, `google.protobuf.Timestamp`, and `enum` names. Always use `protojson.Marshal` / `protojson.Unmarshal`.
  - **Nil-safe getters**: Generated getter methods like `order.GetCustomerId()` safely return the zero value even if `order == nil`, avoiding nil-pointer panics in nested message chains.

```go
package main

import (
	"fmt"
	"log"
	"time"

	ordersv1 "github.com/acme/orders/gen/orders/v1"
	"google.golang.org/protobuf/encoding/protojson"
	"google.golang.org/protobuf/proto"
	"google.golang.org/protobuf/types/known/timestamppb"
)

func main() {
	order := &ordersv1.Order{
		Id:         "ord-1001",
		CustomerId: "cust-42",
		Status:     ordersv1.OrderStatus_ORDER_STATUS_PENDING,
		Items: []*ordersv1.OrderItem{
			{Sku: "KB-MECH-01", Quantity: 1, UnitPriceCents: 14900},
		},
		CouponCode: proto.String("WELCOME10"),
		PaymentMethod: &ordersv1.Order_CardToken{
			CardToken: "tok_visa_4242",
		},
		CreatedAt: timestamppb.New(time.Now().UTC()),
	}

	// 1. Binary wire serialization
	wireBytes, err := proto.Marshal(order)
	if err != nil {
		log.Fatalf("marshal: %v", err)
	}
	fmt.Printf("binary size: %d bytes\n", len(wireBytes))

	// 2. Binary deserialization
	var decoded ordersv1.Order
	if err := proto.Unmarshal(wireBytes, &decoded); err != nil {
		log.Fatalf("unmarshal: %v", err)
	}
	fmt.Printf("decoded order=%s coupon=%s\n", decoded.GetId(), decoded.GetCouponCode())

	// 3. Canonical JSON serialization (always use protojson, not encoding/json)
	jsonBytes, err := protojson.MarshalOptions{
		Multiline:       true,
		EmitUnpopulated: false,
	}.Marshal(&decoded)
	if err != nil {
		log.Fatalf("protojson marshal: %v", err)
	}
	fmt.Println(string(jsonBytes))
}
```

---

### 5. Buf Toolchain: Declarative Config, Linting, Breaking Checks & Codegen

Traditional `protoc` workflows suffer from fragile `-I` include paths, manual plugin binary installation, inconsistent versioning across developer machines, and zero built-in schema governance. **Buf** solves this with a single CLI and declarative YAML config.

- **Core Capabilities**:
  - **Dependency Management (BSR)**: Pulls standard dependencies (e.g., `buf.build/googleapis/googleapis`, `buf.build/bufbuild/protovalidate`) via `buf.yaml` and locks exact digests in `buf.lock`—no vendoring `.proto` files into Git.
  - **Linting (`buf lint`)**: Enforces Google/Buf API design rules (versioned packages `orders.v1`, `*_UNSPECIFIED = 0` enum values, `Request`/`Response` message naming, directory-to-package alignment).
  - **Breaking Change Detection (`buf breaking`)**: Compares current `.proto` schemas against a Git branch/tag or BSR image (`--against '.git#branch=main'`) to block wire-breaking or source-breaking changes in CI.
  - **Code Generation (`buf generate`)**: Executes **remote plugins** on the Buf Schema Registry (zero local `protoc-gen-*` installs required) or local plugins with deterministic versions.
  - **Managed Mode**: Automatically injects language-specific file options like `option go_package = "..."` at generation time, keeping `.proto` files clean and language-agnostic.
  - **Formatting (`buf format -w`)**: Canonical auto-formatter for `.proto` files (analogous to `gofmt`).

#### Interaction

```mermaid
flowchart LR
    Proto[".proto Schemas<br/>(proto/orders/v1/*.proto)"] --> Format["buf format -w<br/>(Canonical Style)"]
    Format --> Lint["buf lint<br/>(API & Naming Rules)"]
    Lint --> Break["buf breaking<br/>(Diff vs main / BSR)"]
    Break --> Gen["buf generate<br/>(buf.gen.yaml + Managed Mode)"]
    Gen --> GoPB["gen/orders/v1/order.pb.go<br/>(Messages)"]
    Gen --> GoGRPC["gen/orders/v1/order_grpc.pb.go<br/>(gRPC Server & Client Stubs)"]
```

#### a. Project Layout & `buf.yaml` (v2)

In Buf v2, `buf.yaml` lives at the repository root and defines all local modules, BSR dependencies, lint rules, and breaking-change rules in one file (replacing the legacy `buf.work.yaml` + per-module `buf.yaml` v1 layout).

```text
orders-service/
├── buf.yaml
├── buf.gen.yaml
├── buf.lock
├── proto/
│   └── orders/
│       └── v1/
│           └── order.proto
└── gen/
    └── orders/
        └── v1/
            ├── order.pb.go
            └── order_grpc.pb.go
```

```yaml
# buf.yaml (v2)
version: v2
modules:
  - path: proto
    name: buf.build/acme/orders
deps:
  - buf.build/googleapis/googleapis
  - buf.build/bufbuild/protovalidate
lint:
  use:
    - STANDARD
breaking:
  use:
    - FILE
```

- **Breaking Check Categories**:

| Category    | Scope Checked                                                                  | When to Use                                                 |
| :---------- | :----------------------------------------------------------------------------- | :---------------------------------------------------------- |
| `FILE`      | Generated code compatibility per file + wire + JSON (strictest, default)       | Public APIs and multi-language SDKs                         |
| `PACKAGE`   | Generated code compatibility per package + wire + JSON (allows moving files)   | Internal monorepos where `.proto` files get refactored      |
| `WIRE_JSON` | Binary wire format + Protobuf JSON compatibility only (ignores code renames)   | Services communicating over HTTP/JSON transcoding + gRPC    |
| `WIRE`      | Binary wire format compatibility only                                          | Internal binary-only storage or high-churn internal RPCs    |

#### b. `buf.gen.yaml` (v2) & Managed Mode

`buf.gen.yaml` declares how code is generated. Using `remote:` plugins runs pinned plugin versions on the BSR so every developer and CI runner produces byte-for-byte identical output without installing `protoc` locally.

```yaml
# buf.gen.yaml (v2)
version: v2
managed:
  enabled: true
  disable:
    # Do not rewrite go_package for external BSR dependencies
    - file_option: go_package
      module: buf.build/googleapis/googleapis
    - file_option: go_package
      module: buf.build/bufbuild/protovalidate
  override:
    # Automatically sets option go_package = "github.com/acme/orders/gen/<dir>"
    - file_option: go_package_prefix
      value: github.com/acme/orders/gen
plugins:
  # Generates *.pb.go (message structs & descriptors)
  - remote: buf.build/protocolbuffers/go:v1.36.5
    out: gen
    opt:
      - paths=source_relative
  # Generates *_grpc.pb.go (gRPC server/client interfaces & stubs)
  - remote: buf.build/grpc/go:v1.5.1
    out: gen
    opt:
      - paths=source_relative
```

> [!TIP]
> For air-gapped environments or offline builds, replace `remote: buf.build/...` with `local: protoc-gen-go` and `local: protoc-gen-go-grpc` (installed via `go install`).

#### c. Essential Buf CLI Workflow

```shell
# Resolve and pin BSR dependencies into buf.lock
buf dep update

# Format all .proto files in place
buf format -w

# Validate API design and naming conventions
buf lint

# Detect breaking changes against the main branch (run in CI on every PR)
buf breaking --against '.git#branch=main'

# Generate Go message and gRPC code into ./gen
buf generate
```
