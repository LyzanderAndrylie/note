# phonenumbers

| Metadata      | Value                                                                                                 |
| ------------- | ----------------------------------------------------------------------------------------------------- |
| Author        | Lyzander Marciano Andrylie                                                                            |
| Creation Date | Sep 5, 2026                                                                                           |
| Last Updated  | Dec 6, 2026                                                                                           |
| Repository    | [nyaruka/phonenumbers](https://github.com/nyaruka/phonenumbers) (`v2.0.11`, libphonenumber `v9.0.38`) |
| Stack         | Go 1.25, Protocol Buffers (`google.golang.org/protobuf`), Unicode (`golang.org/x/text`)               |

## References

- [nyaruka/phonenumbers Repository](https://github.com/nyaruka/phonenumbers): Go port source code, embedded metadata, and release history
- [pkg.go.dev/github.com/nyaruka/phonenumbers/v2](https://pkg.go.dev/github.com/nyaruka/phonenumbers/v2): Public Go API reference for root and enrichment subpackages
- [google/libphonenumber](https://github.com/google/libphonenumber): Upstream Java reference implementation and canonical XML numbering metadata
- [RFC 3966: The tel URI for Telephone Numbers](https://datatracker.ietf.org/doc/html/rfc3966): URI representation standard supported by parsing and formatting
- [indonesian.md](./indonesian.md): Indonesian national numbering plan (Permen No. 14/2018) and ITU-T E.164 structure

## 1. Overview

`nyaruka/phonenumbers` is a production-grade Go port of Google's Java `libphonenumber` library for parsing, validating, formatting, and extracting international phone numbers, along with offline carrier, geographic, and timezone enrichment. Global numbering plans span 240+ territories with shifting area codes, trunk prefixes (`0`), international dialing prefixes (`00`, `011`), shared country codes (NANPA `+1`), non-geographical codes (`+800`), and variable subscriber lengths (2–17 digits), making ad-hoc regular expressions brittle and vulnerable to ReDoS. `phonenumbers` solves this with a deterministic, metadata-driven engine backed by gzipped Protocol Buffer tables embedded directly into the Go binary via `//go:embed`, requiring zero network calls or external databases while maintaining strict behavioral parity with upstream Java `libphonenumber`.

### Usage

Install the module with `go get github.com/nyaruka/phonenumbers/v2`. The snippet below covers the five primary workflows: parsing/validation, multi-standard formatting, live as-you-type formatting, free-text extraction (`iter.Seq`), and offline enrichment.

```go
package main

import (
	"fmt"
	"log"

	"github.com/nyaruka/phonenumbers/v2"
	"github.com/nyaruka/phonenumbers/v2/carrier"
	"github.com/nyaruka/phonenumbers/v2/geocoding"
	"github.com/nyaruka/phonenumbers/v2/timezone"
)

func main() {
	// 1. Parse and validate a national number using a default ISO region
	num, err := phonenumbers.Parse("020 7946 0919", "GB")
	if err != nil {
		log.Fatalf("parse failed: %v", err)
	}
	fmt.Println("Valid:", phonenumbers.IsValidNumber(num), "Type:", phonenumbers.GetNumberType(num))
	// Output: Valid: true Type: 0

	// 2. Format to standard representations (store canonical E.164 in databases)
	fmt.Println("E164:         ", phonenumbers.Format(num, phonenumbers.E164))
	// Output: E164:          +442079460919
	fmt.Println("International:", phonenumbers.Format(num, phonenumbers.INTERNATIONAL))
	// Output: International: +44 20 7946 0919
	fmt.Println("RFC3966:      ", phonenumbers.Format(num, phonenumbers.RFC3966))
	// Output: RFC3966:       tel:+44-20-7946-0919

	// 3. Stateful as-you-type formatting (keep one formatter per input session)
	aytf := phonenumbers.GetAsYouTypeFormatter("US")
	var display string
	for _, ch := range "6502530000" {
		display = aytf.InputDigit(ch)
	}
	fmt.Println("AsYouType:", display)
	// Output: AsYouType: (650) 253-0000

	// 4. Extract numbers from free text via Go 1.23+ range-over-func iterator
	text := "Support: +1 650-253-0000 or (800) 555-0199."
	for match := range phonenumbers.FindNumbers(text, "US") {
		fmt.Printf("Match [%d:%d]: %s\n", match.Start(), match.End(), phonenumbers.Format(match.Number(), phonenumbers.E164))
	}
	// Output:
	// Match [9:24]: +16502530000
	// Match [28:42]: +18005550199

	// 5. Offline enrichment (carrier, geocoding, timezone)
	chNum, _ := phonenumbers.Parse("+41794012345", "CH")
	cName, _ := carrier.GetNameForNumber(chNum, "en")
	geo, _ := geocoding.GetDescriptionForNumber(chNum, "en")
	tzs, _ := timezone.GetTimeZonesForNumber(chNum)
	fmt.Printf("Carrier: %s | Location: %s | Timezones: %v\n", cName, geo, tzs)
	// Output: Carrier: Swisscom | Location: Switzerland | Timezones: [Europe/Zurich]
}
```

## 2. Architecture & Subsystems

The codebase is organized into a root facade/engine package, a standalone metadata subsystem, three optional offline enrichment packages, private low-level primitives, and two CLI tools. Because enrichment subpackages are separate Go packages, callers that only import the root package do not pay the binary size cost of carrier, geocoding, or timezone data blobs.

| Subsystem      | Location                                 | Responsibility                                                                              |
| -------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------- |
| Core Engine    | `.` (`phonenumberutil.go`, etc.)         | Parsing, validation, formatting, `AsYouTypeFormatter`, `PhoneNumberMatcher`, short numbers  |
| Metadata       | `metadata/`                              | Embedded territory protobufs, process-global `Container`, and `metadata.Use` test swap seam |
| Enrichment     | `carrier/`, `geocoding/`, `timezone/`    | Offline mobile carrier, geographic locality, and IANA timezone lookups                      |
| Internal Utils | `internal/`                              | Thread-safe regex cache, Unicode digit normalizer, prefix mapper, binary delta deserializer |
| Tooling & CLI  | `cmd/buildmetadata/`, `cmd/phoneparser/` | Upstream `libphonenumber` metadata sync compiler and CLI phone number inspection tool       |

```mermaid
flowchart TD
    Caller["Go Application"] --> Core["Core Engine (phonenumbers)"]
    Caller --> Enrich["Enrichment (carrier / geocoding / timezone)"]

    Enrich --> Core
    Enrich --> Prefix["internal/prefixmapper & serialize"]
    Enrich --> XText["golang.org/x/text (CLDR Fallback)"]

    Core --> Meta["metadata.Container (Global Singleton)"]
    Core --> Infra["internal (regexcache / character / stringbuilder)"]

    Meta -. "go:embed" .-> MetaBlobs["metadata.xml.gz & countrycode_to_region.xml.gz"]
    Prefix -. "go:embed" .-> EnrichBlobs["carrier / geocoding / timezone data blobs"]
```

### Core Engine (`phonenumbers`)

- **Core Facade**: Implements the ported Java `PhoneNumberUtil` logic alongside `AsYouTypeFormatter`, `PhoneNumberMatcher`, `ShortNumberInfo`, and alternate-format loading.
- **Thread-Safe API**: Exposes top-level functions (`Parse`, `Format`, `IsValidNumber`, `GetNumberType`, `FindNumbers`) plus zero-allocation mutable overloads (`ParseToNumber`, `ParseAndKeepRawInputToNumber`) that reuse caller-supplied `*PhoneNumber` structs.
- **Embedded Supplemental Data**: Embeds short-number and alternate-format XML blobs directly from `data/`.

### Metadata Subsystem (`metadata/`)

- **Territory Numbering Plans**: Owns the compiled `PhoneMetadataCollection` and calling-code-to-region mappings embedded under `metadata/data/`.
- **Startup Indexing**: During package `init()`, `metadata/source.go` decompresses and unmarshals the blobs into an immutable `metadata.Container` keyed by ISO code, non-geographical code (`"001"`), and NANPA membership (`+1`).
- **Test Swap Seam**: Stores the active container as a package singleton that can be temporarily swapped with `metadata.Use(customContainer)` in tests.

### Offline Enrichment (`carrier/`, `geocoding/`, `timezone/`)

- **Carrier Lookup (`carrier/`)**: Verifies that a number is mobile before resolving the operator name via `internal/prefixmapper` against embedded per-language tables.
- **Geographic Lookup (`geocoding/`)**: Strips mobile tokens (such as Argentina's `9`) before querying sub-national area names, falling back to localized CLDR country names via `golang.org/x/text`.
- **Timezone Lookup (`timezone/`)**: Initializes a prefix-to-IANA-slice map once via `sync.Once` and returns `"Etc/Unknown"` when no prefix matches.

### Internal Primitives & Sync Tooling (`internal/`, `cmd/`)

- **Performance Plumbing (`internal/`)**: Houses `regexcache` (compiled regex caching), `character` (Unicode `Nd` normalization across BMP and supplementary planes), `stringbuilder` (index-mutable UTF-8 buffer mirroring Java's `StringBuilder`), and `serialize`/`prefixmapper` (binary prefix table decoders).
- **Upstream Sync & CLI (`cmd/`)**: `cmd/buildmetadata` pulls upstream `google/libphonenumber` releases, compiles XML/text tables into gzipped protobufs and binary maps, and bumps `metadata/version.go`; `cmd/phoneparser` provides a CLI inspection utility.

## 3. Core Flows

### Parsing, Validation & Formatting

Parsing turns arbitrary user input into a canonical `*PhoneNumber` protobuf message before validation or formatting. Inputs are first checked against length and viable-character guards, normalized to ASCII digits (converting vanity letters and non-ASCII Unicode digits), matched against region metadata to strip international (IDD) or national (NDD) prefixes, and checked for valid NSN bounds (2–17 digits).

```mermaid
sequenceDiagram
    participant App as "Caller"
    participant Util as "phonenumbers.Parse / Format"
    participant Meta as "metadata.Container"
    participant Cache as "internal/regexcache"

    App ->> Util: Parse("020 7946 0919", "GB")
    Util ->> Util: Check length <= 250 & normalize Unicode digits
    Util ->> Meta: RegionMetadata("GB")
    Meta -->> Util: PhoneMetadata (CC=44, nationalPrefix="0")
    Util ->> Cache: For(nationalPrefixParsingRule)
    Cache -->> Util: *regexp.Regexp
    Util ->> Util: Strip prefix "0" -> NSN "2079460919" (2..17 digits)
    Util -->> App: *PhoneNumber {CountryCode: 44, NationalNumber: 2079460919}

    App ->> Util: Format(num, E164)
    Util ->> Meta: RegionMetadata("GB")
    Util -->> App: "+442079460919"
```

When validating, `IsPossibleNumberWithReason` performs a fast length/possibility check (`IS_POSSIBLE`, `TOO_SHORT`, `TOO_LONG`, `INVALID_LENGTH`), whereas `IsValidNumber` runs the full region-specific `PhoneNumberDesc` regular expressions via `internal/regexbasedmatcher`.

### Interactive As-You-Type Formatting

`AsYouTypeFormatter` maintains per-session state for live dialpad inputs. On each `InputDigit(rune)` call, the rune is normalized and appended to an internal `stringbuilder.Builder`, candidate `NumberFormat` rules for the region are filtered by `leadingDigitsPatterns`, and accrued digits are injected into a formatting template mask while tracking the user's cursor offset. If digits remain ambiguous, the formatter returns the raw accrued buffer until enough digits disambiguate a pattern. Callers must retain a single `AsYouTypeFormatter` per input session (calling `Clear()` on reset) rather than re-instantiating it on every keystroke.

```mermaid
sequenceDiagram
    participant UI as "UI Dialpad"
    participant AYTF as "AsYouTypeFormatter"
    participant Buf as "internal/stringbuilder"
    participant Cache as "internal/regexcache"

    loop Each keystroke
        UI ->> AYTF: InputDigit(rune)
        AYTF ->> AYTF: Normalize rune & update cursor
        AYTF ->> Buf: WriteByte(digit)
        AYTF ->> AYTF: Filter NumberFormat by leadingDigitsPatterns
        alt Pattern matched
            AYTF ->> Cache: For(formatPattern)
            Cache -->> AYTF: *regexp.Regexp
            AYTF ->> AYTF: Inject accrued digits into template mask
            AYTF -->> UI: "(650) 253-0005"
        else Ambiguous prefix
            AYTF -->> UI: Raw accrued digits
        end
    end
```

### Free-Text Extraction (`FindNumbers`)

`FindNumbers` and `FindNumbersWithLeniency` return a Go 1.23+ `iter.Seq[*PhoneNumberMatch]` iterator that streams through unstructured text in $\mathcal{O}(N)$ time and $\mathcal{O}(1)$ extra space. A candidate regex identifies digit windows, heuristic filters immediately reject false positives like slash-separated dates (`3/10/2011`), timestamps, and publication page citations (`211-227 (2003`), bracket balance and surrounding character boundaries are verified, and surviving candidates are parsed and checked against the chosen `Leniency` level (`POSSIBLE`, `VALID`, `STRICT_GROUPING`, or `EXACT_GROUPING`). Match `Start()` and `End()` report exact Go UTF-8 byte offsets rather than Java UTF-16 code units.

```mermaid
flowchart LR
    Text["Input Text"] --> Scan["Candidate Regex Window"]
    Scan --> Prune["Prune False Positives (Dates / Citations)"]
    Prune --> Context["Verify Brackets & Word Boundaries"]
    Context --> Parse["Parse & Check Leniency"]
    Parse --> Match["Yield *PhoneNumberMatch (UTF-8 Offsets)"]
```

## 4. Underlying Mechanics

### Data & State

The core parsed model is the proto2 `*PhoneNumber` message (`phonenumber.pb.go`). Because proto2 generates pointer fields (`*int32`, `*uint64`, `*string`, `*bool`), the engine cleanly distinguishes unset fields from explicit zero values—critical for fields like `ItalianLeadingZero` and `NumberOfLeadingZeros` (e.g., Milan `+39 02...` keeps its leading zero internationally) and `CountryCodeSource` (`FROM_NUMBER_WITH_PLUS_SIGN`, `FROM_NUMBER_WITH_IDD`, `FROM_DEFAULT_COUNTRY`).

Territory rules live in `PhoneMetadata` (`metadata/phonemetadata.pb.go`), which stores `GeneralDesc`, category-specific `PhoneNumberDesc` regexes (`FixedLine`, `Mobile`, `TollFree`, etc.), `NumberFormat` templates, and dialing prefixes (`InternationalPrefix`, `NationalPrefix`). All runtime state is derived from embedded compressed assets with zero disk or network persistence:

| Runtime Cache / State | Lifecycle                        | Purpose                                                              |
| --------------------- | -------------------------------- | -------------------------------------------------------------------- |
| `metadata.Container`  | Process singleton (`init()`)     | Indexed territory, non-geo, and NANPA lookup maps                    |
| `regexcache`          | Process lifetime (unbounded)     | Compiled `*regexp.Regexp` cache behind `sync.RWMutex`                |
| `prefixmapper.Mapper` | Lazy per-language (`sync.Mutex`) | Decompressed carrier and geocoding prefix maps loaded on first query |
| `timezoneMap`         | Lazy singleton (`sync.Once`)     | Decompressed numeric prefix to `[]string` IANA timezone map          |

### Concurrency & Performance

```mermaid
sequenceDiagram
    participant G1 as "Goroutine 1 (ParseToNumber)"
    participant G2 as "Goroutine 2 (Parse)"
    participant Meta as "metadata.Container (Immutable)"
    participant Cache as "internal/regexcache (RWMutex)"

    par Concurrent read-only metadata lookup
        G1 ->> Meta: RegionMetadata("US") [lock-free]
        Meta -->> G1: *PhoneMetadata
    and Concurrent regex compilation cache
        G2 ->> Cache: RLock() & lookup pattern
        alt Cache Hit
            Cache -->> G2: Cached *regexp.Regexp
        else Cache Miss
            Cache ->> Cache: Lock(), MustCompile & store
            Cache -->> G2: Compiled *regexp.Regexp
        end
    end

    G1 ->> G1: Mutate caller-reused *PhoneNumber (zero heap alloc)
```

All public functions across `phonenumbers`, `carrier`, `geocoding`, and `timezone` are safe for concurrent use across goroutines because `PhoneMetadata` structures are strictly immutable after construction. Dynamic regex compilation—otherwise the dominant CPU cost—is amortized by `internal/regexcache`, where cache hits execute concurrently under `sync.RWMutex.RLock()`.

For high-throughput pipelines, `ParseToNumber` and `ParseAndKeepRawInputToNumber` mutate a caller-supplied `*PhoneNumber` to avoid heap allocations per call. Carrier and geocoding tables stay compressed in binary memory until a caller actually queries a specific BCP-47 language tag. To neutralize ReDoS and heap-exhaustion attacks on untrusted inputs, `parseHelper` enforces `maxInputStringLength = 250` bytes before invoking regexes, clamps NSNs to 2–17 digits, and caps leading-zero counts.

### Notable Algorithms

#### Varint-Delta & String-Interned Prefix Mapping (`internal/serialize`, `internal/prefixmapper`)

Storing hundreds of thousands of carrier and geocoding prefixes as raw strings or JSON would bloat both binary size and RAM. Instead, `cmd/buildmetadata` sorts numeric prefixes and encodes them into gzipped binary tables with two layers of compression: a deduplicated string pool for repeated labels (e.g., `"California"`, `"Swisscom"`) and unsigned variable-length integer (`Uvarint`) delta encoding between consecutive prefixes, where each reconstructed prefix points to a 16-bit string pool index.

![Varint-delta and string-interned prefix mapping example](./attachments/varint_delta_prefix_mapping.jpg)

This reduces each language table to a few kilobytes while keeping lookups to at most 10 hash-map probes.

#### Sentinel-Mask Template Generation (`asyoutypeformatter.go`)

Rather than re-running full regex replacement on partial inputs that do not yet match a complete phone number, `AsYouTypeFormatter` synthesizes a fixed placeholder mask from the selected `NumberFormat` by expanding its digit pattern with sentinel `'9'` characters, then streams accrued digits into those slots one by one:

![Sentinel-mask template generation and progressive digit injection example](./attachments/sentinel_mask_formatting.jpg)

## 5. Runtime, Configuration & Isolation

### Configuration

The library requires zero configuration files or environment variables. Default territory metadata loads automatically from `//go:embed` blobs in package `init()`. Callers supply regional context per call via `defaultRegion` (ISO 3166-1 alpha-2 such as `"US"` or `"GB"`, or `"ZZ"` when requiring an explicit international `+` prefix). For synthetic numbering plans in tests, `metadata.NewContainer` + `metadata.Use(c)` swaps the active container and returns a restore closure designed for `t.Cleanup()`.

### Execution & Isolation

`phonenumbers` is 100% pure Go with zero cgo dependencies and zero runtime filesystem, network, or subprocess access. It compiles cleanly for Linux, macOS, Windows, minimal `scratch`/Alpine containers, and WebAssembly (`GOOS=js GOARCH=wasm`, `GOOS=wasip1`).

### Error Handling & Recovery

Parsing failures return package-level sentinel errors so callers can branch with `errors.Is`:

| Sentinel Error          | Condition                                                                      |
| ----------------------- | ------------------------------------------------------------------------------ |
| `ErrNotANumber`         | Input is empty or contains no viable phone characters                          |
| `ErrNumTooLong`         | Input exceeds `maxInputStringLength` (250 characters) or NSN exceeds 17 digits |
| `ErrInvalidCountryCode` | No `+`/IDD prefix and `defaultRegion` is empty or `"ZZ"`                       |
| `ErrTooShortNSN`        | National significant number is shorter than 2 digits                           |
| `ErrTooShortAfterIDD`   | Valid IDD prefix found, but too few digits remain                              |

Defensive guards also handle malformed RFC 3966 strings (e.g., `tel:` appearing after `phone-context=`) without out-of-bounds slice panics and clamp pathological leading-zero counts before allocation.

## 6. Ecosystem & Extensibility

### Plugins, Hooks & Integrations

There is no runtime plugin loader. Extensibility happens at two boundaries:

- **Upstream Metadata Sync (`cmd/buildmetadata`)**: Running `go run ./cmd/buildmetadata [tag]` clones the specified `google/libphonenumber` release, regenerates all embedded protobufs and binary prefix tables, and bumps `metadata/version.go`.
- **Custom Metadata Injection (`metadata.Use`)**: Applications testing proprietary PBX or internal numbering plans can construct and swap a custom `*metadata.Container` process-wide.

### APIs, Protocols & Registries

The library is consumed strictly as an in-process Go module published on [pkg.go.dev](https://pkg.go.dev/github.com/nyaruka/phonenumbers/v2). It implements standard telecom wire and display formats: **ITU-T E.164** (canonical storage/routing), **ITU-T E.123** (human-readable international/national notation), **RFC 3966** (`tel:` URIs), and **Protocol Buffers v2** for `PhoneNumber` and `PhoneMetadata`.

### Key Dependencies & Related Projects

| Dependency                            | Role                   | Why Chosen                                                                         |
| ------------------------------------- | ---------------------- | ---------------------------------------------------------------------------------- |
| `google.golang.org/protobuf`          | Protobuf runtime       | Official Go runtime for serializing and unmarshaling `PhoneNumber`/`PhoneMetadata` |
| `golang.org/x/text`                   | Unicode & localization | CLDR language and display tables for localized country fallbacks in `geocoding`    |
| `github.com/stretchr/testify` (tests) | Test assertions        | Concise assertions across the large test suite ported from upstream Java           |

Maintained by Nyaruka, the library powers their open-source RapidPro platform and commercial TextIt messaging service while tracking upstream `google/libphonenumber`.

## 7. Distribution & Monetization

### Build & Distribution

Releases are built by synchronizing upstream metadata via `cmd/buildmetadata`, embedding the generated `.gz` assets with `//go:embed`, verifying full Java parity via `go test ./...` across supported Go versions in GitHub Actions, and tagging Semantic Versioning releases (`v2.x.y`) served through the standard Go module proxy. Patch releases typically ship upstream numbering-plan updates; minor releases port upstream logic improvements.

### Licensing & Monetization

`nyaruka/phonenumbers` is completely free and open-source under the **MIT License**. There is no commercial edition, feature gating, telemetry, or API key requirement.

## 8. Design Trade-offs & Limitations

### Key Design Trade-offs

| Decision / Pattern                         | Benefits                                                                       | Trade-offs                                                                            |
| ------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| Strict upstream Java parity                | Exact cross-language behavioral fidelity; mechanical upstream syncing          | Keeps Java-style names and proto2 pointer fields (`*int32`, `*uint64`) in the Go API  |
| Embedded gzipped metadata (`//go:embed`)   | Zero-config offline startup; deterministic behavior in any container/Wasm env  | Adds ~2.5 MB to binary size when all data assets are linked                           |
| Custom varint-delta + interned maps        | Compresses huge carrier/geo tables into kilobytes with fast prefix lookups     | Requires maintaining custom binary encoder/decoder logic in `internal/serialize`      |
| Process-global `metadata.Container`        | Clean package-level API (`phonenumbers.Parse`) without passing context objects | `metadata.Use` mutates global state, preventing parallel execution of synthetic tests |
| Mutable zero-alloc overloads (`*ToNumber`) | Eliminates per-call `*PhoneNumber` heap allocations in hot messaging loops     | Doubles the parsing API surface (`Parse` vs `ParseToNumber`)                          |

### Known Limitations

- **Mobile Number Portability (MNP)**: Offline carrier resolution inspects number prefixes only and cannot detect numbers ported to another operator without a live HLR/telecom dip. Use `carrier.GetSafeDisplayName` to suppress unreliable carrier names in MNP-enabled regions.
- **National Numbers Require a Default Region**: Calling `Parse("020 7946 0919", "")` or `"ZZ"` without a leading `+` fails with `ErrInvalidCountryCode`; callers must supply an ISO region (e.g., from user profile or locale) and persist normalized E.164 strings rather than raw user input.
- **Non-Geographical Calling Codes**: Codes such as `+800` (International Toll Free) map to region `"001"`, have no national trunk prefix or national format, and cannot be resolved to an ISO country.
- **Supplementary-Plane Unicode Digits**: Deliberately diverges from Java's UTF-16 iteration by normalizing all Unicode `Nd` decimal digits (matching the C++ and Python `libphonenumber` ports).
