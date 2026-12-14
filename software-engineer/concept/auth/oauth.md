# OAuth 2.0, OAuth 2.1, and Modern Authorization Architectures

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 24, 2026               |
| Last Updated  | Dec 14, 2026               |

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://datatracker.ietf.org/doc/html/rfc6749): Core roles, client classification, and authorization grants
- [RFC 6750: OAuth 2.0 Bearer Token Usage](https://datatracker.ietf.org/doc/html/rfc6750): Sending bearer access tokens over HTTP
- [RFC 7009: OAuth 2.0 Token Revocation](https://datatracker.ietf.org/doc/html/rfc7009): Standard `/revoke` endpoint for invalidating access and refresh tokens
- [RFC 7523: JWT Profile for OAuth 2.0 Client Authentication](https://datatracker.ietf.org/doc/html/rfc7523): Asymmetric `private_key_jwt` client authentication
- [RFC 7636: Proof Key for Code Exchange (PKCE)](https://datatracker.ietf.org/doc/html/rfc7636): Cryptographic protection against authorization code interception
- [RFC 7638: JSON Web Key (JWK) Thumbprint](https://datatracker.ietf.org/doc/html/rfc7638): Canonical SHA-256 public key fingerprint (`jkt`)
- [RFC 7662: OAuth 2.0 Token Introspection](https://datatracker.ietf.org/doc/html/rfc7662): Back-channel `/introspect` protocol for opaque token validation
- [RFC 7800: Proof-of-Possession Key Semantics for JWTs](https://datatracker.ietf.org/doc/html/rfc7800): `cnf` confirmation claim binding tokens to keys
- [RFC 8252: OAuth 2.0 for Native Apps (AppAuth)](https://datatracker.ietf.org/doc/html/rfc8252): System browser and redirect best practices for mobile/desktop apps
- [RFC 8628: OAuth 2.0 Device Authorization Grant](https://datatracker.ietf.org/doc/html/rfc8628): Authorization flow for smart TVs, CLIs, and input-constrained devices
- [RFC 8705: OAuth 2.0 Mutual-TLS Client Authentication](https://datatracker.ietf.org/doc/html/rfc8705): mTLS client authentication and certificate-bound access tokens
- [RFC 9449: Demonstrating Proof-of-Possession (DPoP)](https://datatracker.ietf.org/doc/html/rfc9449): Application-layer sender-constrained OAuth tokens
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://datatracker.ietf.org/doc/html/rfc9700): Exact `redirect_uri` matching, PKCE, and modern threat mitigations
- [The OAuth 2.1 Authorization Framework (Draft)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1): Consolidated modern OAuth standard removing legacy grants
- [OpenID Connect Core 1.0 Specification](https://openid.net/specs/openid-connect-core-1_0.html): Identity authentication layer built on top of OAuth 2.0
- [jwt.md](./jwt.md): Compact JSON claims representations, JWS/JWE, JWKS, and Phantom Token revocation
- [oidc.md](./oidc.md): OpenID Connect identity layer, ID Token validation, discovery, and workload federation
- [tls.md](./tls.md): Transport Layer Security, mTLS sender-constrained tokens, and X.509 certificate validation
- [workload_identity.md](../kubernetes/workload_identity.md): RFC 8693 OAuth 2.0 token exchange and OIDC federation from Kubernetes to AWS/Google STS
- [common_vulnerabilities.md](../security/common_vulnerabilities.md): CSRF, XSS, SSRF, and access control defenses relevant to OAuth flows

## Description

**OAuth 2.0** ([RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749))—and its consolidated successor **OAuth 2.1**—is a delegated authorization framework that lets client applications access protected APIs on a user's behalf without ever handling the user's primary credentials. It replaces the legacy password-sharing anti-pattern with **scoped, short-lived, revocable tokens** mediated by a dedicated Authorization Server.

## Concepts

### 1. The Delegation Problem: Replacing Password Sharing with Scoped Tokens

Before OAuth, third-party integrations relied on the **Password Anti-Pattern**—asking users for their raw username and password to log in as them—which caused four critical failures:

- **Over-Privileged Access**: Third-party apps gained full account control with no scoped permission boundaries.
- **Indiscriminate Lifetime**: Revoking one integration required changing the user's primary password, breaking every other app.
- **Compromise Blast Radius**: A breach of any third-party client exposed raw primary credentials.
- **No MFA Compatibility**: Automated integrations could not complete interactive multi-factor authentication (WebAuthn, TOTP, SMS).
- **The OAuth Solution**: Insert an Authorization Server intermediary that authenticates the user, captures granular consent (`scope`), and issues short-lived, revocable tokens to the client.

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor RO as Resource Owner (End User)
    participant Web as Web Browser (User-Agent)
    participant Client as Client Application
    participant AS as Authorization Server (IdP)
    participant RS as Resource Server (Protected API)

    RO->>Web: Uses Client Application
    Web->>Client: Requests protected action
    Client-->>Web: Redirects user to AS (requested scope)
    Web->>AS: Opens AS Consent Page (scope=...)
    RO->>AS: Authenticates & authorizes specific scope
    AS-->>Web: Redirects back with Authorization Grant
    Web->>Client: Delivers Authorization Grant
    Client->>AS: Exchanges Grant for Access Token
    AS-->>Client: Issues Scoped Access Token
    Client->>RS: Presents Access Token (Bearer)
    RS-->>Client: Returns Protected Resource
```

---

### 2. Core Protocol Roles, Client Types & Token Artifacts

OAuth separates protocol responsibilities across four roles and draws a strict trust boundary between **observable front-channel redirects** and **trusted back-channel HTTPS calls**.

![oauth_roles_and_trust_boundaries.svg](./attachments/oauth_roles_and_trust_boundaries.svg)

| Role                     | RFC 6749 Designation   | Responsibility                                                                      | Examples                                |
| :----------------------- | :--------------------- | :---------------------------------------------------------------------------------- | :-------------------------------------- |
| **Resource Owner**       | `resource_owner`       | Entity capable of granting access to a protected resource (typically a human user)  | End user in a browser or mobile app     |
| **Client**               | `client`               | Application requesting access to protected resources on the Resource Owner's behalf | Web backend, SPA, mobile app, CLI tool  |
| **Authorization Server** | `authorization_server` | Authenticates the Resource Owner, obtains consent, and issues tokens                | Auth0, Okta, Keycloak, Google Identity  |
| **Resource Server**      | `resource_server`      | Hosts protected APIs and validates access tokens before serving requests            | GitHub REST API, internal microservices |

> [!NOTE]
> The Authorization Server and Resource Server may run inside the same application or be separated into independent distributed services.

- **Client Classification (Credential Secrecy Boundary)**:
  - **Confidential Clients**: Execute on secure servers (Go/Node/Java/Python web backends, BFF proxies, M2M daemons) capable of protecting a `client_secret` or private signing key.
  - **Public Clients**: Execute on end-user devices or browsers (SPAs like React/Vue, iOS/Android apps, desktop/CLI apps) where embedded secrets can be extracted via DevTools, decompilation, or proxies; **never issue static client secrets to public clients**.
- **Core Token & Protocol Artifacts**:
  - **Access Token**: Authorizes API requests (`Authorization: Bearer` or `DPoP`), scoped to specific permissions and short-lived (5–15 min). May be an **Opaque (Reference) Token** validated via `/introspect` ([RFC 7662](https://datatracker.ietf.org/doc/html/rfc7662)) or a **Structured JWT** ([RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519)) validated offline via JWKS.
  - **Refresh Token**: Longer-lived credential used only at `/token` to mint fresh access tokens without re-prompting the user; tracked in rotation families with revocation state.
  - **ID Token (OIDC Extension)**: Signed JWT asserting user authentication (`iss`, `sub`, `aud`, `exp`, `nonce`) targeted at the **Client**, not Resource Servers.
  - **Scope**: Space-delimited permission strings (e.g., `read:reports write:profile`).
  - **`state` Parameter**: Unguessable client-generated nonce echoed back to `/callback` to bind the response to the browser session and defeat Login CSRF.

---

### 3. OAuth Grant Flows & Token Lifecycle

Select a grant based on whether a human user is interactively present, the device's browser/input capability, and whether the client is confidential or public.

#### Interaction

```mermaid
flowchart TD
    Start["What type of client application are you building?"] --> Q1{"Is an end-user interactively logging in?"}
    Q1 -- No --> M2M["Client Credentials Grant (M2M, Daemons, Cron Jobs)"]
    Q1 -- Yes --> Q2{"Does the device have a full browser and rich input?"}
    Q2 -- "No (Smart TV, CLI, IoT)" --> Device["Device Authorization Grant (RFC 8628)"]
    Q2 -- Yes --> Q3{"Confidential Backend or Public Client?"}
    Q3 -- Confidential Backend --> AuthCode["Authorization Code Flow (+ PKCE required in OAuth 2.1)"]
    Q3 -- "Public Client (SPA / Mobile)" --> PKCE["Authorization Code Flow with PKCE (RFC 7636)"]
```

#### a. Authorization Code Flow (Confidential Clients)

Used by server-rendered web backends (Next.js server, Spring Boot, Django, Rails) that keep `client_secret` server-side.

- **Two Channels**: Front-channel browser redirects carry only a single-use **authorization `code`** (short 30–60s TTL, burned on first use); the back-channel HTTPS `POST /token` exchanges `code` + `client_secret` so tokens and secrets never touch the browser URL.

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor User as Resource Owner
    participant Browser as User-Agent (Browser)
    participant Client as Client Web Server
    participant AS as Authorization Server
    participant RS as Resource Server

    User->>Browser: Click "Sign in with OAuth"
    Browser->>Client: GET /login
    Client-->>Browser: 302 Redirect to AS /authorize (response_type=code, client_id, redirect_uri, scope=read:user, state)
    Browser->>AS: GET /authorize
    AS->>User: Render Login & Consent Screen
    User->>AS: Enter Credentials & Authorize App
    AS-->>Browser: 302 Redirect to Client CALLBACK (code=AUTH_CODE, state)
    Browser->>Client: GET /callback?code=AUTH_CODE&state=RANDOM_STATE
    Note over Client: Verify state matches session cookie
    Client->>AS: POST /token (Back-Channel: grant_type=authorization_code, code, redirect_uri, client_id, client_secret)
    AS->>AS: Authenticate client_secret & validate code
    AS-->>Client: 200 OK (access_token, refresh_token, expires_in)
    Client->>RS: GET /api/user (Authorization: Bearer ACCESS_TOKEN)
    RS-->>Client: 200 OK (User Data)
    Client-->>Browser: Session established (HttpOnly Cookie)
```

#### b. Authorization Code Flow with PKCE (RFC 7636)

**PKCE (Proof Key for Code Exchange, pronounced "pixie")** stops **Authorization Code Interception Attacks**, where a malicious app on the same device registers a colliding custom URI scheme (e.g., `myapp://oauth-callback`) to steal the redirected `code` and redeem it without a `client_secret`.

- **Dynamic Per-Request Proof**:
  1. Generate a high-entropy **`code_verifier`** (43–128 chars):
     $$\text{code\_verifier} \in [A\text{-}Za\text{-}z0\text{-}9\text{-}.\_\sim]^{43..128}$$
  2. Derive **`code_challenge`** (`code_challenge_method = "S256"`):
     $$\text{code\_challenge} = \text{BASE64URL-ENCODE}(\text{SHA-256}(\text{code\_verifier}))$$
  3. Send `code_challenge` on front-channel `/authorize`, then prove possession by sending the raw `code_verifier` (which never left client memory) on back-channel `/token`.

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor User as Resource Owner
    participant App as Public Client (SPA / Mobile)
    participant AS as Authorization Server
    participant RS as Resource Server

    Note over App: Generate code_verifier & compute code_challenge = BASE64URL(SHA256(code_verifier))
    App->>AS: GET /authorize (response_type=code, client_id, redirect_uri, code_challenge, code_challenge_method=S256, state)
    AS->>AS: Store code_challenge bound to pending request
    AS->>User: Authenticate & Gather Consent
    User->>AS: Approves
    AS-->>App: Redirect with authorization code (?code=AUTH_CODE&state=STATE)

    App->>AS: POST /token (grant_type=authorization_code, code=AUTH_CODE, client_id, redirect_uri, code_verifier=RAW_VERIFIER)
    AS->>AS: Verify BASE64URL(SHA256(RAW_VERIFIER)) == stored code_challenge
    alt Hash Matches
        AS-->>App: 200 OK (access_token, refresh_token)
        App->>RS: Request Data with Bearer Token
        RS-->>App: 200 OK (Protected Resource)
    else Hash Mismatch or Missing Verifier
        AS-->>App: 400 Bad Request (invalid_grant)
    end
```

> [!IMPORTANT]
> **OAuth 2.1 Mandate**: PKCE (`S256`) is **mandatory for all clients**—including confidential backends—blocking both code interception and authorization code injection across all topologies.

#### c. Client Credentials Flow (Machine-to-Machine)

Used when backend services, daemons, or cron jobs authenticate on their own behalf with no human user (`RFC 6749 §4.4`).

- **No Refresh Tokens**: Unattended services simply re-request `/token` when an access token expires.
- **Confidential Client Authentication Methods** (never for public clients):
  - **Shared Secret (`client_secret`)**: Sent via HTTP Basic (`client_secret_basic`), POST body (`client_secret_post`), or HMAC JWT (`client_secret_jwt`).
  - **Asymmetric Assertion (`private_key_jwt`, [RFC 7523](https://datatracker.ietf.org/doc/html/rfc7523))**: AS stores only the client's public key / JWKS URL; client signs a short-lived `client_assertion` JWT with its private key.
  - **Mutual TLS (`mTLS`, [RFC 8705](https://datatracker.ietf.org/doc/html/rfc8705))**: Client authenticates at the TLS layer with an X.509 client certificate and can bind the issued token to that cert.
- **Optional Sender-Constraining**: Client auth proves identity only to the **AS**; layering **DPoP** ([§6c](#c-sender-constrained-tokens-with-dpop-rfc-9449)) or **mTLS** also binds the returned access token against replay at the Resource Server.

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Daemon as Service A (Client)
    participant AS as Authorization Server
    participant API as Service B (Resource Server)

    Daemon->>AS: POST /token (grant_type=client_credentials, client_id, client_secret, scope=telemetry:read)
    AS->>AS: Authenticate Service A & verify scope
    AS-->>Daemon: 200 OK (access_token, token_type=Bearer, expires_in=3600)
    Note over Daemon: No refresh token issued for M2M
    Daemon->>API: GET /metrics (Authorization: Bearer ACCESS_TOKEN)
    API->>API: Validate token signature & scope
    API-->>Daemon: 200 OK (Metrics Payload)
```

#### d. Device Authorization Flow (RFC 8628)

Used by browserless or input-constrained devices (Apple TV, smart TVs, CLIs, consoles) that offload login to a secondary phone/PC browser.

- **Polling Rate Limit**: Device polls `/token` at the server-specified `interval` (e.g., 5s) while receiving `authorization_pending`; polling too fast triggers `slow_down`, requiring the client to increase its polling interval by at least 5 seconds.

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor User as User
    participant Device as Smart TV / CLI Tool
    participant Phone as User Phone / PC Browser
    participant AS as Authorization Server

    Device->>AS: POST /device/code (client_id=TV_APP, scope=stream:video)
    AS-->>Device: 200 OK {device_code: "DC_998877", user_code: "WDJB-HGTR", verification_uri: "https://auth.example.com/activate", interval: 5}
    Device->>User: Display "Visit https://auth.example.com/activate and enter code: WDJB-HGTR"

    par Polling Loop
        loop Every interval seconds (5s)
            Device->>AS: POST /token (grant_type=urn:ietf:params:oauth:grant-type:device_code, device_code="DC_998877", client_id=TV_APP)
            AS-->>Device: 400 Bad Request (error: authorization_pending)
        end
    and User Authorization
        User->>Phone: Navigates to activation page
        Phone->>AS: GET /activate
        User->>Phone: Enters "WDJB-HGTR" & approves
        Phone->>AS: Authenticate User & Approve Device Request
        AS->>AS: Mark device_code as APPROVED
    end

    Device->>AS: Next poll POST /token
    AS-->>Device: 200 OK (access_token, refresh_token)
    Device->>Device: Store tokens and proceed
```

#### e. Refresh Token Rotation (RTR) & Reuse Detection

Because refresh tokens live far longer than access tokens (days–months vs. 5–15 min), **Refresh Token Rotation (RTR)** issues a new refresh token on every exchange and invalidates the previous one—immediately detecting theft if an already-redeemed token is replayed and revoking the **entire token family**.

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Client as Legit Client
    participant AS as Authorization Server
    participant Attacker as Attacker

    Note over Client,AS: Initial state: Client holds Refresh Token R1
    Client->>AS: POST /token (grant_type=refresh_token, refresh_token=R1)
    AS->>AS: Invalidate R1 & mint Access Token A2 + Refresh Token R2
    AS-->>Client: 200 OK (access_token=A2, refresh_token=R2)

    Note over Attacker: Attacker replays exfiltrated R1
    Attacker->>AS: POST /token (grant_type=refresh_token, refresh_token=R1)
    AS->>AS: REUSE DETECTED — R1 already redeemed
    AS->>AS: Revoke R2, A2, and entire token family
    AS-->>Attacker: 400 Bad Request (invalid_grant)

    Note over Client: Legit client later tries R2
    Client->>AS: POST /token (grant_type=refresh_token, refresh_token=R2)
    AS-->>Client: 400 Bad Request (invalid_grant — session terminated)
    Client->>Client: Force user to re-authenticate
```

#### f. Token Introspection (RFC 7662)

Enables an authorized Resource Server or API Gateway to query the Authorization Server's back-channel `POST /introspect` endpoint for the live `active` status and metadata of **opaque tokens** (or to check real-time revocation of JWTs).

- **Authenticated Caller Only (`RFC 7662 §2.1`)**: Resource Server must authenticate (HTTP Basic, mTLS, or client assertion) so attackers cannot probe tokens or harvest metadata.
- **Uniform Inactive Response (`RFC 7662 §2.2`)**: Expired, revoked, malformed, or nonexistent tokens all return HTTP `200 OK` with `{"active": false}` and no extra claims.
- **Wire Parameters**: Request (`application/x-www-form-urlencoded`) sends `token` (required) + optional `token_type_hint` (`access_token` | `refresh_token`); JSON response returns `active` (required) plus optional `scope`, `client_id`, `username`, `token_type`, `exp`, `iat`, `sub`, `aud`, `iss`, `jti`, and `cnf.jkt`.
- **Trade-Off vs. Offline JWT Validation**: Gives **instant revocation** and **zero claim leakage** (foundation of the Phantom Token Pattern — see [jwt.md](./jwt.md#b-the-token-revocation-problem-4-strategies)), at the cost of a synchronous network hop and runtime AS availability dependency unless cached briefly.

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Client as Client Application
    participant RS as Resource Server (or API Gateway)
    participant AS as Authorization Server (/introspect)

    Client->>RS: GET /api/orders (Authorization: Bearer OPAQUE_ACCESS_TOKEN)
    Note over RS: Token is opaque — cannot validate offline
    RS->>AS: POST /introspect (RS authenticated; token=...&token_type_hint=access_token)
    AS->>AS: Look up token state, expiry, and revocation
    alt Token is valid & active
        AS-->>RS: 200 OK {"active": true, "scope": "read:orders", "sub": "usr_123", "exp": 1795245200}
        RS->>RS: Verify active == true and required scope
        RS-->>Client: 200 OK (Protected Resource)
    else Token expired, revoked, or unknown
        AS-->>RS: 200 OK {"active": false}
        RS-->>Client: 401 Unauthorized (invalid_token)
    end
```

---

### 4. Deprecated Grants Removed in OAuth 2.1

OAuth 2.1 removes two insecure legacy OAuth 2.0 grants completely:

- **Implicit Grant (`response_type=token`)**: Returned `#access_token=...` directly in the browser redirect URL fragment.
  - Leaked tokens via browser history, `Referer` headers, proxy logs, and open redirects; lacked client authentication and could not safely issue refresh tokens.
  - **Replacement**: Authorization Code Flow with PKCE (or BFF).
- **Resource Owner Password Credentials (`ROPC`, `grant_type=password`)**: Sent raw `username` and `password` directly to `/token`.
  - Recreated credential sharing, broke MFA/WebAuthn/FIDO2/SSO redirects, and turned every client into a credential-dumping target.
  - **Replacement**: Authorization Code Flow with PKCE (interactive) or Client Credentials (M2M).

---

### 5. OAuth 2.0 vs. OpenID Connect (OIDC)

OAuth 2.0 handles **authorization** ("what permissions does this client have?"), whereas **OpenID Connect (OIDC)** sits on top of OAuth 2.0 to provide **authentication** ("who is the user?").

- **Hotel Keycard Analogy**: An **OIDC ID Token** is your **Passport / Driver's License** (proves who you are at the front desk); an **OAuth Access Token** is the **Hotel Keycard** (the door lock only checks whether it opens Room 402 until 11:00 AM, not your name).

| Dimension                    | OAuth 2.0 ([RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749)) | OpenID Connect Core 1.0                                    |
| :--------------------------- | :-------------------------------------------------------------------- | :--------------------------------------------------------- |
| **Primary Purpose**          | **Authorization** (delegated access)                                  | **Authentication** (identity verification + SSO)           |
| **Target Audience of Token** | **Resource Server** (API)                                             | **Client Application** (Relying Party)                     |
| **Key Artifact**             | **Access Token** (opaque or JWT)                                      | **ID Token** (always a signed JWT)                         |
| **Standardized Format**      | Token format unspecified in RFC 6749                                  | Strictly standardized JSON claims                          |
| **Identity Claims**          | None guaranteed                                                       | Standard claims (`sub`, `name`, `email`, `email_verified`) |
| **Discovery Mechanism**      | None in core RFC                                                      | `/.well-known/openid-configuration`                        |
| **User Profile API**         | Not standardized                                                      | Standardized `/userinfo` endpoint                          |

**Example Decoded OIDC ID Token Payload (see [oidc.md](./oidc.md) for full verification rules):**

```json
{
  "iss": "https://auth.company.com/",
  "sub": "usr_9988224411",
  "aud": "my-web-app-client-id",
  "exp": 1727220000,
  "iat": 1727216400,
  "auth_time": 1727216390,
  "nonce": "n-0S6_WzA2Mj",
  "email": "alex.dev@company.com",
  "email_verified": true
}
```

---

### 6. Security Threat Models & Cryptographic Defenses

Real-world OAuth attacks target redirect handling, session binding, multi-IdP mix-ups, and stolen bearer tokens.

#### a. Login CSRF & Cryptographic `state` Binding

- **Attack Mechanics**: Attacker initiates OAuth with their own account on `legit-store.com`, stops before following `/callback?code=ATTACKER_CODE`, and tricks a victim into opening that callback URL. The client exchanges `ATTACKER_CODE` and logs the victim into the **attacker's account**, so any credit card or data the victim enters belongs to the attacker.
- **Defense**: Generate a cryptographically random `state`, store it in an `HttpOnly; SameSite=Lax` cookie, send it on `/authorize`, and require `callback.state == cookie.state` before calling `/token` (aborting on mismatch).

#### b. Open Redirectors & Exact `redirect_uri` Matching (RFC 9700)

Loose `redirect_uri` validation (subdomain wildcards like `https://*.example.com/*`, regexes, or unnormalized `startsWith()` prefix checks vulnerable to `/oauth/../../redirect?url=https://evil.com`) lets attackers chain an open redirector on any trusted subdomain to steal authorization codes or tokens.

- **Leakage Channels**: Query-forwarding open redirects copy `?code=...` to `evil.com`; client-side JS/`meta` redirects leak the full URL via `Referer` (absent `Referrer-Policy`); browsers preserve `#fragment` tokens across HTTP `302` redirects.

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor Victim as Victim (User-Agent)
    participant Attacker as Attacker (evil.com)
    participant AS as Authorization Server
    participant VulnEndpoint as Trusted Open Redirect (blog.example.com/out)

    Attacker->>Victim: Crafted /authorize link (redirect_uri=https://blog.example.com/out?next=https://evil.com)
    Victim->>AS: GET /authorize?redirect_uri=https://blog.example.com/out?next=https://evil.com
    Note over AS: Wildcard pattern https://*.example.com/* matches
    Victim->>AS: Authenticates & consents (or SSO auto-approves)
    AS-->>Victim: 302 Redirect to https://blog.example.com/out?next=https://evil.com&code=AUTH_CODE
    Victim->>VulnEndpoint: GET /out?next=https://evil.com&code=AUTH_CODE
    VulnEndpoint-->>Victim: Redirects to https://evil.com (leaks code via query, Referer, or #fragment)
    Victim->>Attacker: Sends request with leaked AUTH_CODE
    Attacker->>AS: POST /token (redeems AUTH_CODE if PKCE absent)
```

> [!CAUTION]
> **OAuth 2.1 / RFC 9700 Rule**: Enforce **exact byte-for-byte string matching** (`RFC 3986 §6.2.1`) against registered `redirect_uri` values—never wildcards, regexes, or unnormalized prefixes. On mismatch, display an error directly without redirecting, and pair with **PKCE** for defense-in-depth.

#### c. Sender-Constrained Tokens with DPoP (RFC 9449)

Standard **Bearer tokens** work like cash—anyone who steals one via XSS or sniffing can replay it anywhere. **DPoP (Demonstrating Proof-of-Possession, [RFC 9449](https://datatracker.ietf.org/doc/html/rfc9449))** binds an access token (and a public client's refresh token) to a client-held asymmetric key pair so every request must also include a fresh, request-specific **DPoP Proof** JWT signed by that private key.

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    actor User as Resource Owner
    participant Client as Client (SPA / Mobile)
    participant AS as Authorization Server
    participant RS as Resource Server

    Note over Client: 1. Generate non-extractable asymmetric key pair (e.g., ES256)
    User->>Client: Click "Sign in"
    Client->>AS: GET /authorize (+ PKCE code_challenge, optional dpop_jkt)
    AS->>User: Authenticate & Consent
    AS-->>Client: 302 Redirect (?code=AUTH_CODE)

    Note over Client: 2. Sign DPoP Proof (typ="dpop+jwt", jwk=PUB_KEY, htm="POST", htu="/token", jti, iat)
    Client->>AS: POST /token (code, code_verifier) + Header DPoP: DPoP_PROOF_JWT
    opt Server requires nonce freshness (RFC 9449 §8)
        AS-->>Client: 400 (error="use_dpop_nonce", Header DPoP-Nonce: NONCE)
        Client->>AS: Retry POST /token with DPoP Proof containing nonce=NONCE
    end
    AS->>AS: Verify PKCE, DPoP signature & jkt = Base64URL(SHA256(jwk))
    Note over AS: Bind access_token (cnf.jkt) & public client refresh_token to jkt
    AS-->>Client: 200 OK (access_token, refresh_token, token_type: "DPoP")

    Note over Client: 3. Sign fresh API DPoP Proof (htm="GET", htu="/api/orders", jti, ath=SHA256(access_token))
    Client->>RS: GET /api/orders (Authorization: DPoP ACCESS_TOKEN + DPoP: DPoP_PROOF_JWT)
    RS->>RS: Verify DPoP sig with proof.header.jwk, match jkt == cnf.jkt, check htm/htu/iat/jti/ath
    RS-->>Client: 200 OK (Protected Resource)

    Note over Client,AS: 4. Refresh calls must present a fresh DPoP proof signed by the same private key
```

- **DPoP Proof Structure (`DPoP` HTTP Header, `RFC 9449 §4.2`)**: Self-signed single-use JWS (`RFC 7515`) created per HTTP request using the client's asymmetric private key (`HS256` and `"none"` forbidden):

```json
{
  "typ": "dpop+jwt",
  "alg": "ES256",
  "jwk": {
    "kty": "EC",
    "crv": "P-256",
    "x": "l8tFrhx-34tV3hRICRDY9zCkDlpBhF42UQUfWVAWBFs",
    "y": "9VE4jf_Ok_o64zbTTlcuNJajHmt6v9TDVrU0CdvGRDA"
  }
}
```

```json
{
  "jti": "e1c9d3f4-8b2a-4c6e-9f1a-2d3b4c5e6f7a",
  "htm": "GET",
  "htu": "https://api.example.com/orders",
  "iat": 1795245100,
  "ath": "fUHyO2r2Z3DZ53EsNrW..._bK3w"
}
```

- **Proof Claims & Signing Flow**:
  - `typ: "dpop+jwt"` blocks cross-protocol token confusion; `jwk` embeds only the **public key** (integrity-protected because it lives inside the signed header); `jti` blocks replay; `htm` and `htu` (URI without query/fragment) bind the proof to one HTTP call; `iat` enforces a tight freshness window; `ath` (`Base64URL(SHA-256(access_token))`) binds the proof to the exact access token; optional `nonce` echoes a server `DPoP-Nonce` header.
  - Client computes `signing_input = Base64URL(header_json) + "." + Base64URL(payload_json)`, signs with `Sign(client_private_key, ASCII(signing_input))` (via `crypto.subtle.sign(...)` in browsers without exposing raw key bytes), and sends `DPoP = signing_input + "." + Base64URL(signature)`.
  - Server extracts `header.jwk`, verifies the signature, and checks its thumbprint against the token's `cnf.jkt`.
- **JWK Thumbprint (`jkt`, [RFC 7638](https://datatracker.ietf.org/doc/html/rfc7638)) & `cnf.jkt` ([RFC 7800](https://datatracker.ietf.org/doc/html/rfc7800))**: Canonical lexicographically sorted required JWK fields (`{crv, kty, x, y}`) → SHA-256 → Base64URL produces a compact `jkt` embedded in JWT `cnf.jkt` (or returned in `/introspect` for opaque tokens).

**Non-Extractable Private Key Storage by Platform:**

| Client Environment       | Recommended Key Storage                                   | Security Properties & Caveats                                                                                                                                                                                                                                                                       |
| :----------------------- | :-------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **SPA (Web Browser)**    | **Web Crypto API** (`extractable: false`) + **IndexedDB** | `crypto.subtle.generateKey(..., false, ["sign"])` stores an opaque `CryptoKey` handle (`localStorage` cannot store it), blocking off-device theft. Active in-tab XSS can still invoke `sign()`—prefer **BFF** ([§7](#7-frontend-architecture-direct-spa-vs-backend-for-frontend-bff)) when possible |
| **iOS Native App**       | **Secure Enclave** + **Keychain**                         | Hardware-generated key (`kSecAttrTokenIDSecureEnclave`); raw private bytes never enter app RAM                                                                                                                                                                                                      |
| **Android Native App**   | **Android Keystore** (**TEE** / **StrongBox**)            | Signing runs inside hardware TEE or StrongBox HSM (`isStrongBoxBacked(true)`)                                                                                                                                                                                                                       |
| **Confidential Backend** | **Cloud KMS / HSM** or **TPM-backed Keystore**            | Signing via KMS/HSM APIs or hardware-sealed vaults keeps keys off plaintext disk/config                                                                                                                                                                                                             |

---

### 7. Frontend Architecture: Direct SPA vs. Backend-For-Frontend (BFF)

Storing OAuth tokens in browser `localStorage` or `sessionStorage` exposes them to XSS theft; even Web Crypto DPoP leaves active in-tab XSS able to sign requests. Modern SPAs eliminate browser token exposure using the **Backend-For-Frontend (BFF)** pattern.

![oauth_spa_vs_bff_architecture.svg](./attachments/oauth_spa_vs_bff_architecture.svg)

- **SPA Never Sees Tokens**: Browser holds only an encrypted `HttpOnly; Secure; SameSite=Strict` session cookie unreadable by JavaScript.
- **Confidential Client Posture**: The BFF server (Next.js API routes, Go/Node proxy, Envoy) authenticates to the AS using a `client_secret` or `private_key_jwt` plus PKCE.
- **Transparent Refresh**: The BFF refreshes expired access tokens server-side before proxying requests with `Authorization: Bearer ...` to downstream Resource Servers.

---

### 8. OAuth 2.0 vs. OAuth 2.1 Summary & Standard Endpoints Reference

OAuth 2.1 consolidates [RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749), [RFC 6750](https://datatracker.ietf.org/doc/html/rfc6750), [RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636), [RFC 8252](https://datatracker.ietf.org/doc/html/rfc8252), and [RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700) into a single secure-by-default baseline.

| Security Dimension                   | OAuth 2.0 Baseline                                                         | OAuth 2.1 Standard                                                                                 |
| :----------------------------------- | :------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------- |
| **PKCE**                             | Optional extension (RFC 7636)                                              | **Mandatory** for all clients using authorization codes                                            |
| **Implicit Grant**                   | Supported (`response_type=token`, `#access_token=...` in URI fragment)     | **Removed completely**                                                                             |
| **Resource Owner Password (ROPC)**   | Supported for legacy apps (`grant_type=password`)                          | **Removed completely**                                                                             |
| **Redirect URI Matching**            | Allowed prefix / wildcard matching                                         | **Exact string match** required (`RFC 3986 §6.2.1`)                                                |
| **Refresh Tokens (Public Clients)**  | Permitted without sender-constraining or rotation                          | Must be **sender-constrained** (DPoP / mTLS) or use **Refresh Token Rotation (RTR)**               |
| **Bearer Token in URI Query String** | Allowed in RFC 6750 §2.3 (`GET /api?access_token=...`), though discouraged | **Explicitly forbidden** (must send via `Authorization` header to prevent log & `Referer` leakage) |

**Standard OAuth 2.0 / OIDC Identity Provider Endpoints:**

| Endpoint                            | Method         | Purpose                                                                                                    | Key Parameters                                                                                            |
| :---------------------------------- | :------------- | :--------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------- |
| `/.well-known/openid-configuration` | `GET`          | OIDC discovery metadata returning endpoint URLs and supported algorithms                                   | None                                                                                                      |
| `/authorize`                        | `GET`          | Front-channel user authentication and consent                                                              | `response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method` |
| `/token`                            | `POST`         | Back-channel code exchange, client credentials, device polling, and token refresh                          | `grant_type`, `code`, `redirect_uri`, `client_id`, `client_secret`, `code_verifier`, `refresh_token`      |
| `/userinfo`                         | `GET` / `POST` | OIDC profile claims endpoint for the authenticated subject                                                 | `Authorization: Bearer <access_token>`                                                                    |
| `/revoke`                           | `POST`         | Invalidate access or refresh tokens ([RFC 7009](https://datatracker.ietf.org/doc/html/rfc7009))            | `token`, `token_type_hint`                                                                                |
| `/introspect`                       | `POST`         | Query live state and metadata of opaque tokens ([RFC 7662](https://datatracker.ietf.org/doc/html/rfc7662)) | `token`, `token_type_hint`                                                                                |
| `/.well-known/jwks.json`            | `GET`          | Public JSON Web Key Set (JWKS) for offline JWT signature verification                                      | None                                                                                                      |
