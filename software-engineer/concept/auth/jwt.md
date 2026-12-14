# JSON Web Token (JWT) & The JOSE Architecture

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 24, 2026               |
| Last Updated  | Dec 14, 2026               |

## References

- [RFC 7519: JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519): Compact JSON claims representation, registered claims, and nested JWT rules
- [RFC 7515: JSON Web Signature (JWS)](https://datatracker.ietf.org/doc/html/rfc7515): Digital signature and MAC compact serialization format
- [RFC 7516: JSON Web Encryption (JWE)](https://datatracker.ietf.org/doc/html/rfc7516): Authenticated encryption (AEAD) and hybrid key wrapping for tokens
- [RFC 7517: JSON Web Key (JWK)](https://datatracker.ietf.org/doc/html/rfc7517): JSON representation of cryptographic keys and JWKS discovery sets
- [RFC 7518: JSON Web Algorithms (JWA)](https://datatracker.ietf.org/doc/html/rfc7518): Cryptographic algorithm identifiers and parameters for JOSE
- [RFC 8037: CFRG ECDH and Signatures in JOSE](https://datatracker.ietf.org/doc/html/rfc8037): EdDSA (Ed25519) and X25519/X448 ECDH algorithms in JOSE
- [RFC 8725: JSON Web Token Best Current Practices](https://datatracker.ietf.org/doc/html/rfc8725): JWT security pitfalls, algorithm validation, and attack mitigations
- [IANA JSON Web Token Claims Registry](https://www.iana.org/assignments/jwt/jwt.xhtml): Standardized public JWT claim names
- [OpenID Connect Core 1.0 Specification](https://openid.net/specs/openid-connect-core-1_0.html): Identity layer specification defining JWT-formatted ID Tokens
- [oauth.md](./oauth.md): OAuth 2.0 / OAuth 2.1 authorization flows, refresh token rotation, introspection, and BFF architecture
- [oidc.md](./oidc.md): OpenID Connect ID Token claims, discovery (`/.well-known/openid-configuration`), and verification rules
- [tls.md](./tls.md): Transport encryption, mTLS, and X.509 PKI layered beneath JWT/OAuth credentials
- [workload_identity.md](../kubernetes/workload_identity.md): Kubernetes projected ServiceAccount JWTs federated with AWS STS and Google STS
- [common_vulnerabilities.md](../security/common_vulnerabilities.md): XSS token theft, CSRF cookie defenses, and related application security mitigations

## Description

A **JSON Web Token (JWT)** ([RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519)) is a compact, URL-safe token format for transferring signed or encrypted JSON claims between parties. It solves centralized session bottlenecks in stateless APIs, federated Single Sign-On (SSO), and microservice architectures by letting resource servers verify identity and authorization claims locally via cryptography under the **JOSE (JSON Object Signing and Encryption)** suite.

## Concepts

### 1. The JOSE Ecosystem: JWT Is a Claims Format Inside JWS or JWE

A JWT is not a standalone cryptographic primitive; it relies on the **JOSE** family of standards for signing, encryption, key distribution, and algorithm negotiation.

| Specification                 | RFC                                                       | Primary Responsibility                                           | Data Visibility                                             |
| :---------------------------- | :-------------------------------------------------------- | :--------------------------------------------------------------- | :---------------------------------------------------------- |
| **JWT** (JSON Web Token)      | [RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519) | Defines JSON claims and semantics (`sub`, `iss`, `exp`)          | Depends on underlying container (JWS vs. JWE)               |
| **JWS** (JSON Web Signature)  | [RFC 7515](https://datatracker.ietf.org/doc/html/rfc7515) | Signs arbitrary payloads using HMAC, RSA, ECDSA, or EdDSA        | **Publicly readable** (Base64URL-encoded, not encrypted)    |
| **JWE** (JSON Web Encryption) | [RFC 7516](https://datatracker.ietf.org/doc/html/rfc7516) | Encrypts arbitrary content using authenticated encryption (AEAD) | **Confidential** (payload is opaque ciphertext)             |
| **JWK** (JSON Web Key)        | [RFC 7517](https://datatracker.ietf.org/doc/html/rfc7517) | Standardized JSON representation of asymmetric/symmetric keys    | Public key/certificate metadata (e.g., JWKS endpoints)      |
| **JWA** (JSON Web Algorithms) | [RFC 7518](https://datatracker.ietf.org/doc/html/rfc7518) | Algorithmic registry and crypto parameters used across JOSE      | Cryptographic definitions (HMAC, RSA, ECDSA, AES-GCM, etc.) |

> [!IMPORTANT]
> In everyday engineering, "JWT" almost always refers to a **JWS Compact Serialization** (the familiar 3-part string). Technically, a JWT can be either a **signed JWS** or an **encrypted JWE**.

---

### 2. Signed JWT (JWS): Compact Structure, Base64URL & Claims

A signed JWT uses **JWS Compact Serialization** ([RFC 7515](https://datatracker.ietf.org/doc/html/rfc7515)) — three Base64URL-encoded segments joined by periods (`.`):

```text
<Header>.<Payload>.<Signature>
```

![jwt_jws_anatomy.svg](./attachments/jwt_jws_anatomy.svg)

#### a. Base64URL Encoding & Header Metadata

JWT segments use **Base64URL** (RFC 4648 §5) instead of standard Base64 so tokens travel safely in URLs, query strings, and HTTP headers without escaping conflicts.

| Standard Base64 Char | Conflicts With                   | Reason for Conflict                                                                                                        | Base64URL Replacement              |
| :------------------- | :------------------------------- | :------------------------------------------------------------------------------------------------------------------------- | :--------------------------------- |
| **`+`**              | URI query strings / form parsing | Reserved in query strings (`?token=...`) and decoded as a space (` `) unless escaped as `%2B`                              | Replaced with **`-`** (hyphen)     |
| **`/`**              | URI path routing                 | Acts as the path segment delimiter in routes (e.g., `/verify/<token>`), splitting the token across segments                | Replaced with **`_`** (underscore) |
| **`=`** (padding)    | Query strings & HTTP delimiters  | Acts as key-value assignment delimiter (`?k=v`, `Cookie: token=...;`); trailing `=` breaks naive parsers or requires `%3D` | **Omitted** (length is inferred)   |

**Header JSON (`alg`, `typ`, `kid`, `cty`):**

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "auth-key-2026-q1"
}
```

- **`alg`**: Signing algorithm (`HS256`, `RS256`, `PS256`, `ES256`, `EdDSA`).
- **`typ`**: Token type, conventionally `"JWT"`.
- **`kid`** (_Key ID_): Matches a specific key in a JSON Web Key Set (JWKS) for zero-downtime key rotation.
- **`cty`** (_Content Type_): Set to `"JWT"` on an outer JWE when nesting a signed JWS inside an encrypted JWE.

> [!WARNING]
> Base64URL is **encoding, not encryption**. Anyone observing a standard JWS can decode the header and payload immediately without the secret or private key.

#### b. Registered, Public & Private Claims

The payload carries JSON **claims** about a principal and token validity:

```json
{
  "iss": "https://auth.example.com",
  "sub": "usr_9941a82f",
  "aud": "https://api.example.com",
  "exp": 1790289600,
  "nbf": 1790286000,
  "iat": 1790286000,
  "jti": "b47c0c16-d3c5-4cb2-83b5-318e470875e1",
  "role": "editor",
  "org_id": "org_5512"
}
```

- **1. Registered Claims (RFC 7519)**:
  - **`iss`** (_Issuer_): Identity provider that minted the token.
  - **`sub`** (_Subject_): Unique identifier of the authenticated **principal** (human user, service account, federated identity, or IoT device).
  - **`aud`** (_Audience_): Intended recipient(s) (e.g., target API URI); resource servers must reject tokens not listing themselves.
  - **`exp`** (_Expiration Time_): Unix timestamp after which the token must be rejected.
  - **`nbf`** (_Not Before_): Unix timestamp before which the token must not be accepted.
  - **`iat`** (_Issued At_): Unix timestamp when the token was created.
  - **`jti`** (_JWT ID_, RFC 7519 §4.1.7): High-entropy unique nonce (typically UUID v4) enabling state-assisted controls:
    - **Single-Use Replay Protection**: Atomically consume high-value one-time tokens (bank transfers, email verification, password resets) via Redis (`SET jti:<token_jti> 1 EX <ttl_remaining> NX`); if `NX` fails, reject as a replay, and let Redis evict the key automatically at `exp`.
    - **Compact Revocation Denylist**: Store the 36-byte `jti` with remaining TTL instead of caching entire 500+ byte JWTs.
    - **Refresh Token Rotation (RTR) Theft Detection** (RFC 6819 §5.2.2.3): Mark each consumed refresh token `jti` used; if a consumed `jti` is resubmitted, a replay collision occurred and the server cannot tell whether the attacker or legitimate user redeemed first—so it revokes the **entire token family/session** and forces re-authentication.
- **2. Public Claims**: Registered in the [IANA JWT Claims Registry](https://www.iana.org/assignments/jwt/jwt.xhtml) or scoped with collision-resistant URIs.
- **3. Private Claims (RFC 7519 §4.3)**: Custom claims agreed between issuer and consumers—never confidential in a JWS (never put passwords, secrets, PII, SSNs, or card numbers here; use JWE for confidential data):
  - **Common Uses**: RBAC (`"role": "editor"`, `"permissions": ["posts:create", "posts:update", "media:upload"]`), multi-tenancy (`"tenant_id": "tenant_enterprise_01"`, `"org_id": "org_5512"` → `WHERE org_id = claims.org_id`), and entitlements (`"plan": "enterprise"`, `"features": ["audit_logs", "sso_enforced"]`).
  - **Token Bloat & Header Limits**: Every request sends `Authorization: Bearer <token>`, so huge permission arrays risk exceeding 8 KB–16 KB reverse-proxy header limits (Nginx, Apache, AWS ALB); keep claims coarse or use compact bitmasks/short scopes.
  - **Stale Authorization State**: Claims are an immutable snapshot until `exp`; mitigate via short TTLs (5–15 min) + refresh rotation, a Redis `jti` denylist + `401` refresh handshake, or the Phantom Token pattern (see [§6b](#b-the-token-revocation-problem-4-strategies)).
  - **Collision Avoidance**: Never shadow registered (`iss`, `sub`, `aud`, `exp`, `nbf`, `iat`, `jti`) or public claim names.

**Principals & Federated Identity Keys in `sub`:**

| Principal Type         | Example `sub` Value                 | Typical Scenario                                     |
| :--------------------- | :---------------------------------- | :--------------------------------------------------- |
| **Human User**         | `usr_98a72f` or `user@example.com`  | End-user web/mobile authentication                   |
| **Service Account**    | `client_svc_payment_processor`      | Machine-to-machine (M2M) microservice calls          |
| **Federated Identity** | `auth0\|64f12ab...` or Google `sub` | Delegated SSO via Auth0, Okta, Google, or Apple OIDC |
| **Device / IoT**       | `device_sensor_temp_04`             | Hardware gateway and telemetry authentication        |

- **Federated Subject Patterns**: Multi-IdP brokers (Auth0, Okta) namespace subjects as `<strategy>|<provider-user-id>` (e.g., `google-oauth2|10928374...`, `github|5839210`, `auth0|64f12ab...`); Google issues an immutable 21-digit numeric `sub` that survives email/name changes; Apple Sign-In generates **pairwise pseudonymous `sub`** values per developer team to prevent cross-app tracking.
- **Compound Primary Key `(iss, sub)`**: Because `sub` is only unique within its issuer (`iss`), never key accounts by mutable `email`—map external identities with:

$$\text{Unique Identity} = (\mathbf{iss}, \mathbf{sub})$$

```text
User Record = Lookup(iss: "https://accounts.google.com", sub: "109283746192837465920")
```

#### c. Signature Generation, MAC vs. Digital Signature & Non-Repudiation

The signature signs the ASCII concatenation of the encoded header and payload:

$$\text{Signing Input} = \text{base64Url}(\text{Header}) \mathbin{\Vert} \text{"."} \mathbin{\Vert} \text{base64Url}(\text{Payload})$$

$$\text{Signature} = \text{Sign}_{\text{Key}}(\text{Hash}(\text{Signing Input}))$$

```text
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secretKey
)
```

- **Why a Plain Hash (`SHA-256`) Is Not Enough**: A MitM attacker can modify message $M \to M'$ and recompute $\text{SHA-256}(M')$. A hash only detects accidental corruption; a **Message Authentication Code (MAC)** combines the message with a symmetric secret key $K$ to guarantee both **data integrity** and **authenticity** (only holders of $K$ can compute $\text{MAC}(K, M')$).
- **Authenticity vs. Non-Repudiation (One-Way Hierarchy)**:
  - **Authenticity** (_"I know it came from you"_): Proves a key holder produced the token. With symmetric `HS256`, Bob knows Alice created it (since Bob knows he didn't).
  - **Non-Repudiation** (_"I can prove to a third party that you wrote it, and you cannot deny it"_): Requires third-party verifiability without plausible deniability. With `HS256`, Alice can claim Bob fabricated the token because Bob also holds secret $K$.
  - $\text{Non-Repudiation} \implies \text{Authenticity}$, but $\text{Authenticity} \not\implies \text{Non-Repudiation}$. Asymmetric digital signatures combine both:

$$\text{Authenticity} + \text{Third-Party Verifiability} = \mathbf{Non\text{-}Repudiation}$$

| Property             | MAC (`HS256`, `HS384`, `HS512`)                            | Digital Signature (`RS256`, `PS256`, `ES256`, `EdDSA`)                         |
| :------------------- | :--------------------------------------------------------- | :----------------------------------------------------------------------------- |
| **Key Architecture** | **Symmetric** (single shared secret key)                   | **Asymmetric** (private key signs, public key verifies)                        |
| **Trust Boundary**   | Every verifier holds the secret and can forge valid tokens | Only the Auth Server holds the private key; verifiers hold only the public key |
| **Non-Repudiation**  | No (any holder of the shared secret could have forged it)  | Yes (mathematical proof that only the private-key holder signed it)            |
| **Computation**      | Very fast (hashing only, $O(1)$ symmetric compute)         | Slower (modular exponentiation or elliptic-curve math)                         |

---

### 3. Encrypted JWT (JWE) & Nested Tokens (Sign-then-Encrypt)

When sensitive claims (PII, session secrets, private attributes) must travel inside the token itself, **JSON Web Encryption (JWE)** ([RFC 7516](https://datatracker.ietf.org/doc/html/rfc7516)) uses a **5-part compact serialization** and a **two-tier hybrid envelope** to provide confidentiality plus tamper-resistance:

```text
<Protected Header>.<Encrypted Key>.<Initialization Vector>.<Ciphertext>.<Authentication Tag>
```

![jwt_jwe_envelope.svg](./attachments/jwt_jwe_envelope.svg)

| Part  | Component                      | Purpose                                                                                                                                     |
| :---- | :----------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------ |
| **1** | **Protected Header**           | Declares key management algorithm (`alg`) and content encryption algorithm (`enc`); bound as AEAD Additional Authenticated Data (AAD)       |
| **2** | **Encrypted Key (JWE EK)**     | Random per-token symmetric Content Encryption Key (CEK) wrapped with the recipient's public key or KEK; empty for direct encryption (`dir`) |
| **3** | **Initialization Vector (IV)** | Unique cryptographic nonce ensuring identical plaintexts never produce identical ciphertexts                                                |
| **4** | **Ciphertext**                 | Encrypted payload bytes                                                                                                                     |
| **5** | **Authentication Tag**         | AEAD integrity tag (e.g., AES-GCM) protecting both the ciphertext and protected header against tampering                                    |

- **Two-Tier Hybrid Envelope**:
  1. Generate a random high-entropy symmetric **Content Encryption Key (CEK)** per token.
  2. Wrap the CEK with the recipient's public key (e.g., `RSA-OAEP-256` or `ECDH-ES+A256KW`).
  3. Encrypt the payload with the CEK using an AEAD cipher (e.g., `A256GCM`), binding the Protected Header as AAD to output **Ciphertext** and **Authentication Tag**.

#### a. Nested JWTs & the AEAD Authenticity Illusion

Even though JWE uses **AEAD** and emits an "Authentication Tag", **AEAD only proves ciphertext integrity against tampering—not sender origin**.

- **Why Asymmetric JWE Alone Fails Origin Proof**: Encryption uses the recipient's **public** key, so any attacker can encrypt forged claims (`{"role": "admin"}`) and generate a valid AEAD tag; decryption succeeds with zero proof of who authored the token.
- **Why Symmetric JWE Alone Still Falls Short**: With a shared key (`dir` / `A256KW`), the recipient (or any service in a shared-key mesh) can forge tokens—providing zero non-repudiation and a wide shared-secret blast radius.
- **Always Sign-then-Encrypt (RFC 7519 §5.2 & §7.1)**:
  1. Sign claims with the issuer's private key to produce an inner **JWS**.
  2. Encrypt the entire JWS string as the payload of an outer **JWE** with the recipient's public key, setting outer header `cty: "JWT"`.
  3. **Why not Encrypt-then-Sign?** An eavesdropper could strip the outer signature and re-sign the untouched ciphertext with their own key (a forwarding attack), tricking the recipient into crediting the attacker as the author.

| Token Architecture            | Confidentiality | Integrity  |   Sender Authenticity   | Non-Repudiation | Common Use Case                                                             |
| :---------------------------- | :-------------: | :--------: | :---------------------: | :-------------: | :-------------------------------------------------------------------------- |
| **JWS Alone**                 |   No (public)   |    Yes     |   Yes (issuer-signed)   |       Yes       | Standard OAuth 2.0 / OIDC ID Tokens                                         |
| **JWE Alone** _(Asymmetric)_  |       Yes       | Yes (AEAD) | No (anyone with pubkey) |       No        | Point-to-point encryption when sender is already authenticated (e.g., mTLS) |
| **Nested JWT** _(JWS in JWE)_ |       Yes       |    Yes     |           Yes           |       Yes       | High-security identity delegation, financial APIs (FAPI), health records    |

#### Interaction

```mermaid
flowchart TD
    subgraph Verification ["Nested JWT Verification Flow (Recipient Side)"]
        TokenIn["Received JWE Token"]
        --> DecryptJWE["1. Decrypt Outer JWE (Recipient Private Key)"]
        DecryptJWE --> AEADCheck{"AEAD Tag Valid?"}
        AEADCheck -- No --> RejectJWE["REJECT: JWE Tampered / Corrupted"]
        AEADCheck -- Yes --> ExtractPayload["Extracted Plaintext (Header cty: 'JWT')"]
        ExtractPayload --> ParseJWS["2. Parse Inner JWS Token"]
        ParseJWS --> VerifyJWS["3. Verify Inner JWS Signature (Issuer Public Key)"]
        VerifyJWS --> SigCheck{"Signature Valid?"}
        SigCheck -- No --> RejectJWS["REJECT: Untrusted Issuer / Forged Token"]
        SigCheck -- Yes --> ValidateClaims["4. Validate Claims (exp, iss, aud, nbf)"]
        ValidateClaims --> Pass["ACCEPT: Authenticated & Confidential"]
    end
```

---

### 4. Key Distribution & Algorithms: JWK, JWKS, and JWA

**JSON Web Keys (JWK, [RFC 7517](https://datatracker.ietf.org/doc/html/rfc7517))** replace PEM/X.509 blobs with standard JSON objects published as a **JSON Web Key Set (JWKS)** at `https://auth.example.com/.well-known/jwks.json`, enabling automated zero-downtime key rotation via header `kid`.

**Example RSA & EC Public JWKs and a JWKS Endpoint Response:**

```json
{
  "keys": [
    {
      "kty": "RSA",
      "use": "sig",
      "alg": "RS256",
      "kid": "k-2026-auth-01",
      "n": "u1W1gh...[Base64URL Modulus]...",
      "e": "AQAB"
    },
    {
      "kty": "EC",
      "crv": "P-256",
      "use": "sig",
      "kid": "k-2026-ec-01",
      "x": "f83OJ3D2xFmT4v74...",
      "y": "x_daQJJea3DBBQni..."
    }
  ]
}
```

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant API as Resource Server (API)
    participant IdP as Auth Provider (IdP)

    Note over API,IdP: Periodic background sync or cache miss
    API->>IdP: GET /.well-known/jwks.json
    IdP-->>API: 200 OK { keys: [kid: "k1", kid: "k2"] }
    Note over API: In-memory cache keys (TTL: 12-24h)

    Client->>API: HTTP Request + Bearer JWT (header: kid="k2")
    Note over API: Lookup "k2" in cached JWKS
    Note over API: Verify signature locally with public key
    API-->>Client: 200 OK Response
```

**JSON Web Algorithms (JWA, [RFC 7518](https://datatracker.ietf.org/doc/html/rfc7518) & [RFC 8037](https://datatracker.ietf.org/doc/html/rfc8037)):**

| Category                     | Algorithms                | Description & Security Posture                                                                                                                              |
| :--------------------------- | :------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Symmetric Signing**        | `HS256`, `HS384`, `HS512` | HMAC-SHA2; fast, but requires sharing the secret across issuer and every verifier                                                                           |
| **Asymmetric Signing (RSA)** | `RS256`, `RS384`, `RS512` | RSASSA-PKCS1-v1_5; legacy standard with universal compatibility                                                                                             |
| **Asymmetric Signing (PSS)** | `PS256`, `PS384`, `PS512` | RSASSA-PSS with MGF1; **recommended over RS256** for tighter security proofs (random oracle model) and resilience to padding attacks (e.g., Bleichenbacher) |
| **Elliptic Curve Signing**   | `ES256`, `ES384`, `ES512` | ECDSA over NIST curves (`P-256`, `P-384`, `P-521`); small keys, compact signatures, fast verification                                                       |
| **Edwards Curve Signing**    | `EdDSA` (Ed25519)         | [RFC 8037](https://datatracker.ietf.org/doc/html/rfc8037); side-channel resistant, fast, minimal signature size; state-of-the-art choice                    |
| **JWE Key Encryption**       | `RSA-OAEP-256`, `ECDH-ES` | Wraps or derives the per-token CEK in JWE Part 2                                                                                                            |
| **JWE AEAD Cipher**          | `A128GCM`, `A256GCM`      | Authenticated encryption for JWE payload ciphertext + integrity tag                                                                                         |

---

### 5. Access & Refresh Token Lifecycle Across Microservices

Production architectures pair short-lived stateless **JWT Access Tokens** (e.g., 15 min) with long-lived stateful **Opaque Refresh Tokens** (e.g., 30 days) stored in Redis/DB so API gateways validate hot-path traffic with zero database I/O while preserving session revocation at refresh boundaries.

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor User as User / Client
    participant Auth as Authorization Server
    participant Gateway as API Gateway / Service A
    participant ServiceB as Microservice B
    participant DB as Redis (Revocation / Session Store)

    User->>Auth: POST /oauth/token (Credentials or auth code)
    Note over Auth: Validate credentials<br/>Mint Access Token (JWT, 15m exp)<br/>Mint Refresh Token (Opaque, 30d exp)
    Auth->>DB: Store Refresh Token & Session State
    Auth-->>User: Return { access_token (JWT), refresh_token }

    User->>Gateway: GET /orders (Authorization: Bearer access_token)
    Note over Gateway: Stateless verification:<br/>1. Verify signature via cached JWKS<br/>2. Check exp, nbf, iss, aud
    Gateway->>ServiceB: Forward request + Validated User Identity
    ServiceB-->>Gateway: Response data
    Gateway-->>User: 200 OK + Order Data

    Note over User,Gateway: After 15 minutes (Access Token expires)

    User->>Gateway: GET /orders (Bearer expired_token)
    Gateway-->>User: 401 Unauthorized (Token Expired)

    User->>Auth: POST /oauth/token (grant_type=refresh_token)
    Auth->>DB: Validate & Rotate Refresh Token
    Auth-->>User: Return New { access_token, new_refresh_token }
```

---

### 6. Security Pitfalls, Revocation Strategies & Browser Storage

Most JWT compromises stem from trusting header metadata, leaking plaintext claims, neglecting revocation, or storing tokens in XSS-exposed browser storage ([RFC 8725](https://datatracker.ietf.org/doc/html/rfc8725)).

#### a. Cryptographic Exploits (`alg: "none"`, Algorithm Confusion & Data Leakage)

- **`alg: "none"` Exploit**: RFC 7515 defined `"none"` for unsigned tokens; vulnerable verifiers accepted forged tokens when an attacker altered payload claims (e.g., `"role": "admin"`), set `{"alg": "none"}`, and stripped the signature. **Mitigation**: Explicitly allowlist permitted algorithms and reject `"none"`.
- **Algorithm Confusion (HMAC vs. RSA)**: An attacker fetches the server's public RSA key from `/.well-known/jwks.json`, alters the payload, changes header `alg` from `RS256` to `HS256`, and computes an HMAC using the public RSA key bytes as the symmetric secret. A naive verifier that reads `alg` from the untrusted header and passes the RSA public key into a generic verify call accepts the forgery. **Mitigation**: Bind each key strictly to its expected algorithm family and never let the token header choose symmetric vs. asymmetric verification.
- **Sensitive Data Leakage in JWS**: JWS payloads are plaintext Base64URL; never embed passwords, hashes, PII, or connection strings—use **JWE** or store sensitive data server-side behind an opaque reference ID.

```go
// Safe verification: explicitly restrict allowed asymmetric algorithms
parsedToken, err := jwt.Parse(tokenStr, keyFunc, jwt.WithValidMethods([]string{"RS256", "PS256"}))
```

##### Interaction

```mermaid
flowchart TD
    Attacker["Attacker"] -->|"1. Grab public RSA key from /.well-known/jwks.json"| Attacker
    Attacker -->|"2. Modify payload: role = 'admin'"| Forged["Forged Token"]
    Attacker -->|"3. Change header: alg = 'HS256'"| Forged
    Attacker -->|"4. Sign token using HMAC with RSA Public Key as secret"| Forged
    Forged -->|"5. Send token"| Server["Vulnerable Server"]
    Server -->|"6. Server passes RSA Public Key into jwt.Parse()"| VulnLib{"Library checks alg"}
    VulnLib -->|"Lib sees 'HS256', treats RSA public key bytes as HMAC secret"| Exploited["EXPLOITED: Signature verified"]
```

#### b. The Token Revocation Problem (4 Strategies)

Pure stateless verification ($O(1)$ CPU signature check, zero DB I/O) cannot invalidate a token before `exp`—creating the **Stale Scope / Revocation Dilemma** after logout, role demotion, or account compromise.

![jwt_revocation_strategies.svg](./attachments/jwt_revocation_strategies.svg)

- **Strategy A — Short Lifetimes (Passive Acceptance)**: Issue 5–15 min access tokens paired with rotating refresh tokens. Pure stateless CPU checks (zero network I/O), accepting a 5–15 min staleness window.
- **Strategy B — Immediate Revocation via `jti` Denylist + Refresh Handshake**: On role change or logout, write `SET blacklist:jti:<token_jti> 1 EX <ttl_remaining>` to Redis. The API/gateway checks Redis and returns `401 Unauthorized` (`error: "token_revoked"`); the client's HTTP interceptor transparently calls `/oauth/token?grant_type=refresh_token` to obtain a fresh JWT with updated scopes and retries the request.
- **Strategy C — User Security Stamp / Epoch Versioning**: Embed `"ver": 3` (or rely on `"iat"`) in the JWT and store a per-user `token_version` or `user:<id>:min_iat` cutoff in Redis/DB. Incrementing the version on global logout or permission change rejects any token with `claims.ver < user.current_ver` or `claims.iat < min_iat` with minimal memory footprint.
- **Strategy D — Phantom Token Pattern (Perimeter Translation)**: Standardized by gateways like Kong, Envoy, and Apigee:
  - **Outside Perimeter (Public Internet ↔ API Gateway)**: Client receives only an **opaque reference token** (`ref_7f9b8c2d-e5a1-4321-9988`)—zero internal claim leakage and instant revocation by deleting the store entry.
  - **Inside Perimeter (API Gateway ↔ Microservices)**: Gateway introspects the opaque token once at the edge, swaps it for an ultra-short-lived **internal signed JWT** (30–60s TTL), and forwards it downstream so internal microservices verify statelessly with 0 network hops.

| Architecture                          | Propagation Delay  | Network I/O per Request | Data Leakage to Client        | Best Suited For                                     |
| :------------------------------------ | :----------------- | :---------------------- | :---------------------------- | :-------------------------------------------------- |
| **Short TTL Only (5–15 min)**         | 5–15 minutes       | **Zero** (pure CPU)     | Moderate (payload visible)    | Standard B2B / B2C web applications                 |
| **`jti` / Version Denylist in Redis** | **Instant (0 ms)** | 1 cache lookup (~0.5ms) | Moderate (payload visible)    | Financial, healthcare, high-security APIs           |
| **Phantom Token Pattern**             | **Instant (0 ms)** | 1 edge lookup only      | **Zero** (opaque string only) | Enterprise microservices, public mobile/SPA clients |

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    actor Client as Client App
    participant API as Resource Server / Gateway
    participant Redis as Redis (Denylist Cache)
    participant Auth as Auth Server (IdP)

    Note over Admin,Auth: Strategy B: Immediate jti Denylist + Transparent Refresh
    Admin->>Auth: Revoke Role / Demote User (remove "admin")
    Auth->>Redis: SET blacklist:jti:tok_1 1 EX ttl_remaining

    Client->>API: GET /admin/dashboard (Bearer JWT with "admin", jti=tok_1)
    API->>Redis: EXISTS blacklist:jti:tok_1 -> YES (Blocked)
    API-->>Client: 401 Unauthorized (error: "token_revoked")

    Note over Client,Auth: Client HTTP interceptor refreshes transparently
    Client->>Auth: POST /oauth/token (grant_type=refresh_token)
    Auth->>Auth: Query fresh roles from DB (now "viewer")
    Auth-->>Client: 200 OK (New JWT [role: "viewer", jti=tok_2] + Rotated Refresh)

    Client->>API: GET /user/dashboard (Bearer New JWT)
    API->>Redis: EXISTS blacklist:jti:tok_2 -> NO
    API-->>Client: 200 OK (Updated permissions enforced)
```

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client App (Public Internet)
    participant GW as API Gateway (Perimeter)
    participant Store as Token Store / Redis
    participant SvcA as Order Service
    participant SvcB as Payment Service

    Note over Client,GW: Strategy D: Phantom Token Pattern
    Client->>GW: GET /orders (Authorization: Bearer ref_random_uuid)
    GW->>Store: Introspect / Validate opaque token
    Store-->>GW: Valid (User: 123, Org: 5512, Role: Editor)
    Note over GW: Swap opaque token for internal 30-60s JWT
    GW->>SvcA: GET /orders (Bearer eyJhbGciOi... internal JWT)
    Note over SvcA: Stateless CPU verification (0ms store I/O)
    SvcA->>SvcB: Internal RPC (Bearer eyJhbGciOi...)
    Note over SvcB: Stateless authorization
    SvcB-->>SvcA: 200 OK
    SvcA-->>GW: 200 OK
    GW-->>Client: 200 OK
```

#### c. Browser Token Storage: `localStorage` vs. `HttpOnly` Cookies

| Storage Mechanism                        | XSS Risk                                                          | CSRF Risk                                                         |
| :--------------------------------------- | :---------------------------------------------------------------- | :---------------------------------------------------------------- |
| **`localStorage` / `sessionStorage`**    | **Vulnerable**: any rogue script or supply-chain dep steals token | Immune (must be attached explicitly via JS header)                |
| **`HttpOnly; Secure; SameSite` Cookies** | **Immune to token theft**: JavaScript cannot read `HttpOnly`      | Requires CSRF defense (`SameSite=Lax/Strict` or Anti-CSRF tokens) |

> [!CAUTION]
> Never store sensitive access or refresh tokens in browser `localStorage` or `sessionStorage`. Use **`HttpOnly; Secure; SameSite=Lax/Strict`** cookies or the **Backend-For-Frontend (BFF)** proxy pattern (see [oauth.md](./oauth.md)).

---

### 7. Choosing a Token Format: JWT vs. JWE vs. Opaque vs. PASETO

Select the token format based on revocation strictness, payload confidentiality, cross-vendor interoperability, and exposure to JOSE algorithm agility.

| Feature / Metric             | JWT (JWS)                 | JWE                        | Opaque Session Tokens        | PASETO (Platform-Agnostic Security Tokens)   |
| :--------------------------- | :------------------------ | :------------------------- | :--------------------------- | :------------------------------------------- |
| **Format**                   | 3 Base64URL parts         | 5 Base64URL parts          | Random string (e.g., UUID)   | Versioned prefix (`v4.public.`, `v4.local.`) |
| **Stateless Verification**   | Yes (public key / secret) | Yes (private key / secret) | **No** (DB/Redis lookup)     | Yes                                          |
| **Payload Privacy**          | Visible                   | Fully encrypted            | Server-side only             | Public (`public`) or encrypted (`local`)     |
| **Revocation Ease**          | Hard (needs cache/epoch)  | Hard (needs cache/epoch)   | **Instant** (delete key/row) | Hard                                         |
| **Cipher Negotiation**       | In header (`alg` agility) | In header (`alg` + `enc`)  | N/A                          | **None** (hardcoded modern crypto suites)    |
| **Algorithm Confusion Risk** | Possible if misconfigured | Lower                      | None                         | **Impossible by design**                     |
| **Payload Size**             | Moderate (~300–800 bytes) | Large (~1–2 KB)            | Minimal (~32–64 bytes)       | Moderate                                     |

#### Interaction

```mermaid
flowchart TD
    Start["Requirement Evaluation"] --> Q1{"Need instant zero-latency revocation on every request?"}
    Q1 -- Yes --> UseOpaque["Use Opaque Session Tokens (Redis / DB)"]
    Q1 -- No --> Q2{"Does payload contain sensitive PII or secrets?"}
    Q2 -- Yes --> Q3{"Can you adopt non-JOSE standards?"}
    Q3 -- Yes --> UsePasetoLocal["Use PASETO v4.local (AEAD symmetric)"]
    Q3 -- No --> UseJWE["Use JWE (RFC 7516) or Nested JWS in JWE"]
    Q2 -- No --> Q4{"Need cross-vendor / OIDC interoperability?"}
    Q4 -- Yes --> UseJWS["Use JWS (RFC 7515) with RS256/PS256/ES256 & JWKS"]
    Q4 -- No --> UsePasetoPublic["Consider PASETO v4.public (no alg confusion)"]
```

**Quick Reference Summary:**

| Concept        | Structure                                   | Key RFC             | Primary Use Case                                       |
| :------------- | :------------------------------------------ | :------------------ | :----------------------------------------------------- |
| **JWS**        | `Header.Payload.Signature` (3 parts)        | RFC 7515            | Stateless API authentication, OpenID Connect ID Tokens |
| **JWE**        | `Header.EncKey.IV.Ciphertext.Tag` (5 parts) | RFC 7516            | Transferring confidential data over untrusted channels |
| **JWK / JWKS** | JSON key objects and key-set endpoints      | RFC 7517            | Public key sharing, automated zero-downtime rotation   |
| **JWA**        | Cryptographic algorithm identifier registry | RFC 7518 / RFC 8037 | Signing, key-wrapping, and AEAD algorithm definitions  |
| **Nested JWT** | JWS signed inside JWE encrypted wrapper     | RFC 7519 §5.2, §7.1 | Authenticated origin + strict confidentiality          |

---

### 8. Reference Implementations (Go & TypeScript)

#### a. Go (`golang-jwt/jwt/v5`): Asymmetric Signing & Algorithm-Pinned Verification

```go
package main

import (
	"crypto/rsa"
	"fmt"
	"time"

	"github.com/golang-jwt/jwt/v5"
)

type CustomClaims struct {
	UserID string `json:"user_id"`
	Role   string `json:"role"`
	jwt.RegisteredClaims
}

// GenerateToken creates an RS256-signed JWT with kid for JWKS matching
func GenerateToken(privateKey *rsa.PrivateKey, keyID string, userID string, role string) (string, error) {
	now := time.Now()
	claims := CustomClaims{
		UserID: userID,
		Role:   role,
		RegisteredClaims: jwt.RegisteredClaims{
			Issuer:    "https://auth.example.com",
			Subject:   userID,
			Audience:  jwt.ClaimStrings{"https://api.example.com"},
			ExpiresAt: jwt.NewNumericDate(now.Add(15 * time.Minute)),
			NotBefore: jwt.NewNumericDate(now),
			IssuedAt:  jwt.NewNumericDate(now),
			ID:        "unique-nonce-uuid",
		},
	}

	token := jwt.NewWithClaims(jwt.SigningMethodRS256, claims)
	token.Header["kid"] = keyID

	return token.SignedString(privateKey)
}

// VerifyToken enforces signature, allowed RSA methods, issuer, and audience
func VerifyToken(tokenString string, publicKey *rsa.PublicKey) (*CustomClaims, error) {
	token, err := jwt.ParseWithClaims(
		tokenString,
		&CustomClaims{},
		func(t *jwt.Token) (any, error) {
			// Accept only RSA / RSA-PSS signing methods to prevent algorithm confusion
			switch t.Method.(type) {
			case *jwt.SigningMethodRSA, *jwt.SigningMethodRSAPSS:
				return publicKey, nil
			default:
				return nil, fmt.Errorf("unexpected signing method: %v", t.Header["alg"])
			}
		},
		jwt.WithIssuer("https://auth.example.com"),
		jwt.WithAudience("https://api.example.com"),
		jwt.WithValidMethods([]string{"RS256", "PS256"}),
	)
	if err != nil {
		return nil, fmt.Errorf("token validation failed: %w", err)
	}

	if claims, ok := token.Claims.(*CustomClaims); ok && token.Valid {
		return claims, nil
	}

	return nil, fmt.Errorf("invalid token claims")
}
```

#### b. TypeScript (`jose`): Generating & Decrypting a 5-Part JWE

```typescript
import { CompactEncrypt, compactDecrypt, generateSecret } from "jose";

async function runJWEDemo() {
  // 1. Generate or load a 256-bit symmetric key for A256GCM
  const secretKey = await generateSecret("A256GCM");

  const payload = JSON.stringify({
    sub: "user_12345",
    ssn: "000-12-3456", // Sensitive claim protected by JWE encryption
    scope: "admin:billing",
  });

  // 2. Encrypt into 5-part JWE compact string ('dir' = direct encryption with shared key)
  const jwe = await new CompactEncrypt(new TextEncoder().encode(payload))
    .setProtectedHeader({ alg: "dir", enc: "A256GCM" })
    .encrypt(secretKey);

  console.log("JWE String (5 dot-separated parts):", jwe);

  // 3. Decrypt and enforce exact allowed key-management and content algorithms
  const { plaintext, protectedHeader } = await compactDecrypt(jwe, secretKey, {
    contentEncryptionAlgorithms: ["A256GCM"],
    keyManagementAlgorithms: ["dir"],
  });

  const decryptedClaims = JSON.parse(new TextDecoder().decode(plaintext));
  console.log("Decrypted Claims:", decryptedClaims);
  console.log("Protected Header:", protectedHeader);
}
```
