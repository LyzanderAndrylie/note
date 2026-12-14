# Transport Layer Security (TLS), mTLS, and Public Key Infrastructure (PKI)

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 24, 2026               |
| Last Updated  | Dec 14, 2026               |

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://datatracker.ietf.org/doc/html/rfc8446): Modern 1-RTT/0-RTT TLS protocol, mandatory PFS, AEAD suites, and encrypted handshake messages
- [RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2](https://datatracker.ietf.org/doc/html/rfc5246): Legacy 2-RTT TLS protocol specification
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://datatracker.ietf.org/doc/html/rfc5280): X.509 v3 certificate structure, extensions, path validation, and CRLs
- [RFC 6962: Certificate Transparency](https://datatracker.ietf.org/doc/html/rfc6962): Public append-only CT logs and Signed Certificate Timestamps (SCTs)
- [RFC 8555: Automatic Certificate Management Environment (ACME)](https://datatracker.ietf.org/doc/html/rfc8555): Automated domain validation, certificate issuance, and renewal
- [RFC 8659: DNS Certification Authority Authorization (CAA)](https://datatracker.ietf.org/doc/html/rfc8659): DNS records restricting which CAs may issue certificates for a domain
- [Mozilla Server Side TLS Guidelines](https://wiki.mozilla.org/Security/Server_Side_TLS): Recommended TLS cipher suites and web server hardening profiles
- [oauth.md](./oauth.md): Mutual TLS (mTLS) client authentication and certificate-bound OAuth access tokens
- [oidc.md](./oidc.md): HTTPS transport security for OIDC discovery, JWKS distribution, and token exchanges
- [jwt.md](./jwt.md): Layer 7 bearer tokens paired with TLS or mTLS for defense-in-depth authorization
- [architecture.md](../kubernetes/architecture.md): mTLS and X.509 PKI securing Kubernetes control-plane and worker-node communication
- [grpc.md](../distributed-systems/grpc.md): Transport encryption and mTLS authentication for gRPC channels
- [nats.md](../distributed-systems/nats.md): TLS and mTLS (`verify_and_map`) client authentication in NATS clusters

## Description

**Transport Layer Security (TLS)** ([RFC 5246](https://datatracker.ietf.org/doc/html/rfc5246), [RFC 8446](https://datatracker.ietf.org/doc/html/rfc8446)) is the cryptographic protocol that secures network traffic (HTTPS, gRPC, FTPS, database connections) against eavesdropping, tampering, and impersonation. Backed by **Public Key Infrastructure (PKI)** and **X.509 certificates**, TLS authenticates server identities—and with **Mutual TLS (mTLS)**, client identities too—before deriving fast symmetric session keys for bulk data encryption.

## Concepts

### 1. Security Pillars, Network Stack Position & Hybrid Cryptography

TLS succeeds the broken, obsolete **SSL 2.0/3.0** protocols and delivers confidentiality, integrity, and authenticity by combining asymmetric and symmetric cryptography.

| Pillar              | Security Goal                                                          | TLS Mechanism                                                                   | Cryptographic Primitive                     |
| :------------------ | :--------------------------------------------------------------------- | :------------------------------------------------------------------------------ | :------------------------------------------ |
| **Confidentiality** | Prevents eavesdropping on in-transit payloads                          | Bulk encryption with high-speed symmetric session keys (AES-NI accelerated)     | AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305 |
| **Integrity**       | Prevents tampering, injection, or undetected bit modification          | Authenticated Encryption with Associated Data (AEAD) rejects any altered record | GHASH (GCM), Poly1305                       |
| **Authenticity**    | Proves peer identity and blocks Man-in-the-Middle (MitM) impersonation | Digital signatures verified up a trusted Certificate Authority (CA) chain       | RSA, ECDSA (`P-256`, `P-384`), Ed25519      |

- **Network Stack Position**: Operates above TCP (Layer 4) and immediately below Application protocols (Layer 7: HTTP/1.1, HTTP/2, gRPC, SMTP, WebSocket, PostgreSQL). In **HTTP/3**, TLS 1.3 is embedded directly inside **QUIC** over UDP.
- **Hybrid Cryptosystem**: Heavy **asymmetric cryptography** runs only during the initial handshake to authenticate identities and derive a shared secret; lightweight **symmetric AEAD ciphers** encrypt all subsequent record-layer traffic.
- **Key TLS Extensions**: **SNI** (Server Name Indication) lets one IP host multiple TLS domains, and **ALPN** (Application-Layer Protocol Negotiation) selects HTTP/2 or HTTP/1.1 during the handshake.

> [!NOTE]
> Although "SSL certificate" remains common shorthand, **SSL 2.0 and SSL 3.0 are cryptographically broken**. Production systems should permit only **TLS 1.2** (hardened AEAD) and **TLS 1.3**.

---

### 2. X.509 v3 Certificates, CA Hierarchy & Chain of Trust

**Public Key Infrastructure (PKI)** eliminates pre-shared keys per host by binding public keys to identities inside **X.509 v3 certificates** ([RFC 5280](https://datatracker.ietf.org/doc/html/rfc5280)) signed hierarchically by trusted **Certificate Authorities (CAs)**.

![tls_x509_chain_of_trust.svg](./attachments/tls_x509_chain_of_trust.svg)

#### a. X.509 Certificate Fields, Signing & File Formats

An X.509 certificate is **not encrypted**—anyone can parse its ASN.1 `TBSCertificate` payload; the CA's signature guarantees only integrity and authenticity.

- **Critical Certificate Fields**:
  - **Subject Alternative Name (SAN)**: Authoritative hostname/IP match list (`DNS:api.example.com`, `DNS:*.example.com`, `IP:10.0.0.1`). Legacy **Common Name (`CN`)** is deprecated for hostname validation (RFC 2818, RFC 6125) and ignored by modern clients (Chrome, Go, `curl`); missing or mismatched SAN aborts the handshake.
  - **Issuer & Validity (`NotBefore` / `NotAfter`)**: Identifies the signing CA and bounds active lifetime (public CAs historically capped at **398 days**, progressively tightening toward **47–90 days**).
  - **Basic Constraints**: `CA:TRUE` authorizes signing child certs (optionally bounded by `pathlen:N` intermediate depth); `CA:FALSE` marks an end-entity leaf cert.
  - **Key Usage & Extended Key Usage (EKU)**: `digitalSignature` (signing handshakes), `keyEncipherment` (legacy RSA key wrap), `keyCertSign` (CAs), `serverAuth` (TLS server), and `clientAuth` (mTLS client).
- **CA Signing vs. Client Verification**:
  1. **CA Signs**: Computes `digest = SHA256(TBSCertificate)` and signs it with the parent CA's private key: `SignatureValue = Sign(CA_PrivateKey, digest)`.
  2. **Client Parses & Verifies**: Parses raw ASN.1 `TBSCertificate` without any key, re-computes `expected_digest = SHA256(TBSCertificate)`, and verifies `SignatureValue` with the parent CA's public key (RSA recovers and compares the digest; ECDSA/Ed25519 runs verification math over `(CA_PublicKey, expected_digest, SignatureValue)`).

| Format / Extension                       | Encoding                                         | Contents                                                 | Common Use Case                                                          |
| :--------------------------------------- | :----------------------------------------------- | :------------------------------------------------------- | :----------------------------------------------------------------------- |
| **PEM** (`.pem`, `.crt`, `.cer`, `.key`) | Base64 ASCII with `-----BEGIN ...-----` wrappers | Single cert, cert chain, or private key                  | Linux, Nginx, Apache, Go, Docker, Kubernetes                             |
| **DER** (`.der`)                         | Raw binary ASN.1                                 | Single certificate or private key                        | Java keystores, Windows native tools, smartcards                         |
| **PKCS#12 / PFX** (`.p12`, `.pfx`)       | Password-encrypted binary archive                | Bundles leaf cert + intermediate chain + **private key** | Windows IIS, Azure, macOS Keychain, enterprise mTLS client certs         |
| **PKCS#7 / P7B** (`.p7b`, `.p7c`)        | Base64 or binary                                 | Certificate chain only (**never private keys**)          | Windows certificate distribution, Java keystores                         |
| **PKCS#8** (`BEGIN PRIVATE KEY`)         | PEM / DER private key wrapper                    | Algorithm-agnostic private key (RSA, ECDSA, Ed25519)     | Modern crypto libraries (replaces legacy PKCS#1 `BEGIN RSA PRIVATE KEY`) |

#### b. Chain of Trust, Trust Stores, ACME Issuance & Revocation

- **Why Intermediate CAs Exist**: Root CA private keys (4096-bit RSA / P-384 ECDSA) stay **offline in air-gapped vaults/HSMs**. Online Intermediate CAs handle day-to-day automated signing in HSMs; if an intermediate is compromised, only it is revoked while the Root remains intact.
- **How Chrome Validates a Server Chain (`[Leaf, Intermediate]` → Local Root)**:
  1. **Leaf Validation (`api.example.com`)**: Matches hostname against SAN, verifies validity window, confirms `CA:FALSE`, `digitalSignature`, and `serverAuth`, matches `Issuer` / `Authority Key Identifier (AKI)` to Intermediate's `Subject` / `Subject Key Identifier (SKI)`, and verifies the signature with the intermediate's public key.
  2. **Intermediate Validation**: Builds the chain from the server's bundle (or cache / `AIA caIssuers` fallback), checks `CA:TRUE`, `pathlen`, and `keyCertSign`, and verifies its signature with the Root CA's public key.
  3. **Root Trust Anchor**: Confirms the Root CA exists in the local **Chrome Root Store** (or OS store for private/corporate CAs)—a Root is trusted because it is pre-installed, not because it is self-signed. Missing anchor → `NET::ERR_CERT_AUTHORITY_INVALID`.
  4. **Revocation & CT**: Evaluates pushed **CRLSets** and server-provided **OCSP Stapling**, and requires valid **Signed Certificate Timestamps (SCTs)** from public Certificate Transparency logs (missing SCTs → `NET::ERR_CERTIFICATE_TRANSPARENCY_REQUIRED`).
- **Root Trust Stores by Platform**:
  - **OS Stores**: Windows (`certmgr.msc` / CryptoAPI), macOS (`Keychain Access.app`), Linux (`/etc/ssl/certs/ca-certificates.crt` on Debian/Ubuntu; `/etc/pki/tls/certs/ca-bundle.crt` on RHEL/CentOS).
  - **App/Runtime Stores**: Firefox (Mozilla NSS), Chrome (Chrome Root Program), Java (`$JAVA_HOME/lib/security/cacerts`), Go (OS roots by default; override via `crypto/x509.NewCertPool()`).
- **ACME Issuance ([RFC 8555](https://datatracker.ietf.org/doc/html/rfc8555)) & Validation Tiers**: Tools like Let's Encrypt, Certbot, Caddy, and Kubernetes `cert-manager` automate CSR submission and HTTP-01 / DNS-01 domain proof without exposing private keys. CA vetting tiers: **DV** (automated domain control), **OV** (domain + legal business verification), and **EV** (strict legal/physical vetting).
- **Certificate Revocation Mechanisms**:
  - **CRL (Certificate Revocation List)**: Periodic list of revoked serials — large, stale, and slow.
  - **OCSP (Online Certificate Status Protocol)**: Real-time client lookup to CA — adds latency and leaks user browsing history to the CA.
  - **OCSP Stapling (Recommended)**: Web server periodically caches a signed, timestamped OCSP proof from the CA and staples it directly into the TLS handshake — zero client latency and preserves privacy.

##### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Server as Server Admin / ACME Agent
    participant CA as Certificate Authority (e.g. Let's Encrypt)
    participant DNS as DNS / Web Server (Validation)

    Note over Server: 1. Generate Private Key (never leaves server) & signed CSR
    Server->>CA: Submit CSR (domain: api.example.com, SANs, Public Key)
    CA->>Server: Issue Challenge (HTTP-01 or DNS-01)
    Server->>DNS: Provision Challenge (_acme-challenge TXT record)
    CA->>DNS: Verify Challenge Proof
    DNS-->>CA: Challenge Verified
    Note over CA: 2. Sign Leaf Certificate with Intermediate CA HSM Key
    CA-->>Server: Return Leaf Cert + Intermediate Bundle (fullchain.pem)
    Server->>Server: Install fullchain.pem + private.key
```

---

### 3. TLS Handshake Protocol: PFS, TLS 1.2 vs. TLS 1.3 & `CertificateVerify`

The TLS handshake negotiates ciphers, authenticates peers, and derives shared symmetric session keys without transmitting them over the wire.

![tls_12_vs_13_handshake.svg](./attachments/tls_12_vs_13_handshake.svg)

- **Perfect Forward Secrecy (PFS) via ECDHE**: Legacy static RSA key exchange let an attacker who recorded traffic decrypt **all historical sessions** if the server's private key leaked years later. Modern TLS generates ephemeral per-connection **ECDHE** keypairs, derives the Pre-Master Secret, and immediately wipes the ephemeral private keys so future key compromise never exposes past sessions.
- **TLS 1.3 Overhaul ([RFC 8446](https://datatracker.ietf.org/doc/html/rfc8446))**:
  - Cuts handshake latency from **2-RTT to 1-RTT** by sending an optimistic key share (e.g., X25519) in `ClientHello`.
  - Encrypts all handshake messages after `ServerHello`—including `{Certificate}`—hiding server identity from passive eavesdroppers.
  - Removes static RSA key exchange, custom DH groups, CBC ciphers (eliminating POODLE/BEAST/Lucky13 padding oracles), RC4, MD5, and SHA-1.
  - Restricts negotiation to **5 AEAD-only cipher suites**: `TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`, `TLS_CHACHA20_POLY1305_SHA256`, `TLS_AES_128_CCM_SHA256`, and `TLS_AES_128_CCM_8_SHA256`.
- **Proof of Private Key Possession**: Because X.509 certificates are public and replayable, the sender must sign live handshake state with its leaf private key:
  - **TLS 1.3 (`{CertificateVerify}`)**: Server (and mTLS client) signs the hash of the full handshake transcript (`ClientHello` through `Certificate`) plus a TLS 1.3 context string; fresh `ClientRandom`/`ServerRandom`/key shares prevent cross-session replay.
  - **TLS 1.2**: Server using ECDHE/DHE signs `(ClientRandom + ServerRandom + ECDHE Params)` inside **`ServerKeyExchange`**; an mTLS client sends **`CertificateVerify`**.

| Feature                        | TLS 1.2 (RFC 5246)                                        | TLS 1.3 (RFC 8446)                                         |
| :----------------------------- | :-------------------------------------------------------- | :--------------------------------------------------------- |
| **Handshake Latency**          | 2-RTT                                                     | **1-RTT** (0-RTT PSK resumption)                           |
| **Server Certificate Privacy** | Transmitted in **plaintext**                              | **Encrypted** on the wire                                  |
| **Key Exchange**               | Static RSA, DH, DHE, ECDHE                                | **ECDHE, DHE only** (mandatory PFS)                        |
| **Supported Cipher Suites**    | Dozens (including legacy CBC, RC4, 3DES if misconfigured) | **5 AEAD-only suites**                                     |
| **Cipher Suite Syntax**        | `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`                   | `TLS_AES_128_GCM_SHA256` (decoupled from key exchange/sig) |
| **Integrity Check**            | Separate MAC (HMAC-SHA1/SHA256) or AEAD                   | Integrated **AEAD** only                                   |
| **Security Posture**           | Vulnerable if misconfigured                               | Secure by default                                          |

> [!WARNING]
> **TLS 1.3 0-RTT Early Data Replay Risk**: 0-RTT PSK resumption sends encrypted application data in the very first packet, but an attacker can record and replay that packet. Allow 0-RTT **only for idempotent requests** (e.g., side-effect-free `GET`), never for state-mutating calls (`POST /api/pay`).

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Server

    Note over Client: Generate ephemeral Key Share (e.g., X25519)
    Client->>Server: ClientHello + Key Share (Supported Ciphers, ClientRandom, SNI)
    Note over Server: Select AEAD cipher, generate Key Share, derive Handshake Secret
    Server->>Client: ServerHello + Key Share
    Note over Client,Server: All subsequent handshake messages are ENCRYPTED
    Server->>Client: {EncryptedExtensions} (ALPN, etc.)
    Server->>Client: {Certificate} (Encrypted Server Cert Chain)
    Server->>Client: {CertificateVerify} (Leaf private-key signature over transcript)
    Server->>Client: {Finished} (HMAC of transcript using Traffic Secret)
    Note over Client: Derive secret, verify Cert Chain, CertificateVerify & Finished
    Client->>Server: {Finished}
    Client->>Server: Encrypted Application Data (1-RTT complete)
    Server-->>Client: Encrypted Response
```

---

### 4. Mutual TLS (mTLS): Bidirectional Zero-Trust Authentication

In standard one-way TLS, only the server proves its identity; in **Mutual TLS (mTLS)**, both peers exchange and verify X.509 certificates at Layer 4/6 before any HTTP payload is parsed.

![tls_oneway_vs_mtls.svg](./attachments/tls_oneway_vs_mtls.svg)

- **Primary Production Use Cases**:
  - **East-West Microservices & Zero Trust**: Service meshes (**Istio**, **Linkerd**, **Consul** with **Envoy** sidecars) automatically issue and rotate short-lived workload certs for internal **east-west** RPCs (horizontal service-to-service traffic inside a cluster, distinct from **north-south** edge traffic from external clients through a Load Balancer / Ingress / API Gateway).
  - **Financial & Open Banking APIs**: Open Banking, SWIFT, and payment processors enforce mTLS so unauthenticated clients are dropped at the TLS layer.
  - **IoT & Hardware Devices**: Factory-provisioned certificates sealed inside **TPM** or **Secure Enclave** chips authenticate smart meters, medical devices, and connected vehicles.

| Dimension                 | mTLS                                    | API Key                        | OAuth 2.0 / JWT                    |
| :------------------------ | :-------------------------------------- | :----------------------------- | :--------------------------------- |
| **OSI Layer**             | Layer 4 / 6 (Transport / TLS)           | Layer 7 (HTTP header)          | Layer 7 (`Authorization` header)   |
| **Authentication Timing** | Before HTTP parsing begins              | After TCP + TLS handshake      | After TCP + TLS handshake          |
| **Tamper / Theft Safety** | Cannot forge without client private key | Vulnerable to log/config leaks | Replayable if bearer token leaks   |
| **Revocation**            | CA revocation, CRL, short cert TTL      | DB / Redis lookup              | Short TTL, denylist, introspection |
| **Performance**           | One-time handshake cost                 | Trivial string compare         | Asymmetric/HMAC signature verify   |
| **Browser Ergonomics**    | Poor (manual client cert install)       | Native (HTTP headers)          | Native (headers / cookies)         |

#### Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Server

    Client->>Server: ClientHello (supported ciphers, key shares)
    Server->>Client: ServerHello + Key Share
    Server->>Client: {EncryptedExtensions}
    Server->>Client: {CertificateRequest} (Accepted Client CA Distinguished Names)
    Server->>Client: {Certificate} (Server Leaf + Intermediate Chain)
    Server->>Client: {CertificateVerify} (Server transcript signature)
    Server->>Client: {Finished}

    Note over Client: Validate Server Cert, select matching Client Cert, sign transcript
    Client->>Server: {Certificate} (Client Leaf Cert, EKU=clientAuth)
    Client->>Server: {CertificateVerify} (Client private-key signature)
    Client->>Server: {Finished}

    Note over Server: Verify Client Cert against Client CA pool & extract CN/SAN identity
    Client->>Server: Encrypted Application Request (Mutual Trust Established)
```

---

### 5. Hands-On PKI & OpenSSL / `curl` Operations

#### a. Inspecting & Debugging Live TLS and Local Certificates

```shell
# 1. Connect to a remote server and dump its full certificate chain
openssl s_client -connect github.com:443 -showcerts

# 2. Force TLS 1.3 handshake inspection
openssl s_client -connect github.com:443 -tls1_3

# 3. Test SNI explicitly against a raw IP
openssl s_client -connect 140.82.121.4:443 -servername github.com

# 4. Inspect a local PEM certificate (SAN, issuer, extensions, validity)
openssl x509 -in cert.pem -text -noout

# 5. Confirm a private key matches a certificate (both SHA-256 hashes must be identical)
openssl x509 -noout -pubkey -in cert.pem | openssl sha256
openssl pkey -pubout -in private.key | openssl sha256

# 6. Check certificate expiration timestamp
openssl x509 -enddate -noout -in cert.pem
```

#### b. Building a Private Two-Tier PKI (Root CA → Server & mTLS Client Certs)

```shell
# === Step 1: Create Self-Signed Root CA (ECDSA P-256, 10 years) ===
openssl ecparam -name prime256v1 -genkey -noout -out root-ca.key
openssl req -x509 -new -nodes -key root-ca.key -sha256 -days 3650 \
  -subj "/C=US/ST=CA/O=Internal Security/CN=Internal Root CA" \
  -out root-ca.crt

# === Step 2: Issue Server Certificate with SAN & serverAuth ===
openssl ecparam -name prime256v1 -genkey -noout -out server.key
openssl req -new -key server.key \
  -subj "/C=US/ST=CA/O=Engineering/CN=localhost" \
  -out server.csr

cat <<EOF > server-ext.cnf
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature
# Add keyEncipherment above only when using RSA keys
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
DNS.1 = localhost
IP.1 = 127.0.0.1
EOF

openssl x509 -req -in server.csr -CA root-ca.crt -CAkey root-ca.key \
  -CAcreateserial -out server.crt -days 365 -sha256 -extfile server-ext.cnf

# === Step 3: Issue mTLS Client Certificate with clientAuth ===
openssl ecparam -name prime256v1 -genkey -noout -out client.key
openssl req -new -key client.key \
  -subj "/C=US/ST=CA/O=Engineering/CN=service-billing-client" \
  -out client.csr

cat <<EOF > client-ext.cnf
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature
extendedKeyUsage = clientAuth
EOF

openssl x509 -req -in client.csr -CA root-ca.crt -CAkey root-ca.key \
  -CAcreateserial -out client.crt -days 365 -sha256 -extfile client-ext.cnf
```

#### c. Testing HTTPS & mTLS with `curl`

```shell
# 1. Standard HTTPS verified against custom Root CA
curl --cacert root-ca.crt https://localhost:8443/

# 2. Mutual TLS presenting client certificate and private key
curl --cacert root-ca.crt \
     --cert client.crt \
     --key client.key \
     https://localhost:8443/api/secure

# 3. Verbose handshake trace
curl -v --cacert root-ca.crt --cert client.crt --key client.key https://localhost:8443/api/secure
```

---

### 6. Production Implementations (Go `crypto/tls` & Nginx mTLS Termination)

#### a. Go mTLS Server (`server.go`) & Client (`client.go`)

```go
package main

import (
	"crypto/tls"
	"crypto/x509"
	"fmt"
	"log"
	"net/http"
	"os"
)

func main() {
	serverCert, err := tls.LoadX509KeyPair("server.crt", "server.key")
	if err != nil {
		log.Fatalf("failed to load server cert/key: %v", err)
	}

	caCert, err := os.ReadFile("root-ca.crt")
	if err != nil {
		log.Fatalf("failed to read Root CA: %v", err)
	}
	clientCertPool := x509.NewCertPool()
	if !clientCertPool.AppendCertsFromPEM(caCert) {
		log.Fatal("failed to append Root CA to client cert pool")
	}

	tlsConfig := &tls.Config{
		Certificates: []tls.Certificate{serverCert},
		ClientAuth:   tls.RequireAndVerifyClientCert, // Enforce mTLS
		ClientCAs:    clientCertPool,
		MinVersion:   tls.VersionTLS13,
	}

	http.HandleFunc("/api/secure", func(w http.ResponseWriter, r *http.Request) {
		if r.TLS != nil && len(r.TLS.PeerCertificates) > 0 {
			clientCommonName := r.TLS.PeerCertificates[0].Subject.CommonName
			fmt.Fprintf(w, "Hello authenticated client: %s\n", clientCommonName)
			return
		}
		http.Error(w, "no client certificate verified", http.StatusUnauthorized)
	})

	server := &http.Server{Addr: ":8443", TLSConfig: tlsConfig}
	log.Println("Starting mTLS server on :8443 (TLS 1.3 enforced)...")
	if err := server.ListenAndServeTLS("", ""); err != nil {
		log.Fatalf("server error: %v", err)
	}
}
```

```go
package main

import (
	"crypto/tls"
	"crypto/x509"
	"fmt"
	"io"
	"log"
	"net/http"
	"os"
)

func main() {
	clientCert, err := tls.LoadX509KeyPair("client.crt", "client.key")
	if err != nil {
		log.Fatalf("failed to load client cert/key: %v", err)
	}

	caCert, err := os.ReadFile("root-ca.crt")
	if err != nil {
		log.Fatalf("failed to read Root CA: %v", err)
	}
	rootCertPool := x509.NewCertPool()
	if !rootCertPool.AppendCertsFromPEM(caCert) {
		log.Fatal("failed to append Root CA to root pool")
	}

	client := &http.Client{
		Transport: &http.Transport{
			TLSClientConfig: &tls.Config{
				Certificates: []tls.Certificate{clientCert},
				RootCAs:      rootCertPool,
				MinVersion:   tls.VersionTLS13,
			},
		},
	}

	resp, err := client.Get("https://localhost:8443/api/secure")
	if err != nil {
		log.Fatalf("request failed: %v", err)
	}
	defer resp.Body.Close()

	body, _ := io.ReadAll(resp.Body)
	fmt.Printf("Status: %s\nResponse: %s\n", resp.Status, string(body))
}
```

#### b. Nginx Reverse Proxy: mTLS Termination & Identity Forwarding

```nginx
server {
    listen 443 ssl;
    http2 on; # Nginx 1.25.1+ syntax (replaces legacy `listen 443 ssl http2;`)
    server_name api.example.com;

    # Server TLS certificate
    ssl_certificate /etc/nginx/certs/server.crt;
    ssl_certificate_key /etc/nginx/certs/server.key;

    # Enforce TLS 1.3 and AEAD-only TLS 1.2
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
    ssl_prefer_server_ciphers off;

    # mTLS Client Authentication
    ssl_client_certificate /etc/nginx/certs/root-ca.crt;
    ssl_verify_client on;
    ssl_verify_depth 2;

    location / {
        proxy_set_header X-Client-DN $ssl_client_s_dn;
        proxy_set_header X-Client-Serial $ssl_client_serial;
        proxy_set_header X-Client-Verify $ssl_client_verify;

        proxy_pass http://internal-service:8080;
    }
}
```

---

### 7. TLS Attack Surfaces, Defenses & Architecture Comparison

| Threat / Failure Mode      | Attack / Failure Mechanism                                                   | Structural Defense                                                                      |
| :------------------------- | :--------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------- |
| **SSL Stripping**          | Active attacker downgrades initial `http://` navigation to plaintext HTTP    | **HSTS** (`Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`)    |
| **Rogue CA / Forged Cert** | Compromised CA silently issues unauthorized certificate for your domain      | **Certificate Transparency (RFC 6962)** (≥2 CT log SCTs) + **DNS CAA (RFC 8659)**       |
| **Padding Oracles (CBC)**  | POODLE, BEAST, Lucky 13 exploit legacy CBC padding/MAC ordering              | Enforce **TLS 1.3** or AEAD-only (`GCM` / `Poly1305`) suites in TLS 1.2                 |
| **SNI Metadata Leakage**   | Cleartext SNI in `ClientHello` reveals target hostname to ISPs/eavesdroppers | **Encrypted Client Hello (ECH)** using public keys published in DNS `HTTPS` (`type 65`) |
| **Cert Expiration Outage** | Unmonitored leaf certificate expires in production                           | Automated **ACME** renewal (`cert-manager`, `certbot`) with 30-day expiry alerts        |

**DNS CAA Record Example (RFC 8659):**

```text
example.com. IN CAA 0 issue "letsencrypt.org"
example.com. IN CAA 0 iodef "mailto:security@example.com"
```

**Production Hardening Checklist:**

- Disable SSL 2.0, SSL 3.0, TLS 1.0, and TLS 1.1; allow only **TLS 1.2 (AEAD)** and **TLS 1.3**.
- Enforce **PFS** (eliminate static RSA key exchange) and validate **SANs** (never CN).
- Automate rotation via ACME at least **30 days** before expiry, enable **OCSP Stapling**, deploy **HSTS**, and enforce **mTLS** on east-west service RPCs.

**Security Architecture Summary:**

| Architecture              | Identification Mechanism            | Validation                                               | Trust Boundary                                       | Best Suited For                                  |
| :------------------------ | :---------------------------------- | :------------------------------------------------------- | :--------------------------------------------------- | :----------------------------------------------- |
| **Standard TLS (1-way)**  | Server certificate only             | Client validates server                                  | Client trusts server; client anonymous at TLS layer  | Public websites, consumer mobile apps            |
| **mTLS (2-way)**          | Server cert + client cert           | Bidirectional validation at Layer 4/6                    | Both peers cryptographically proven                  | Service mesh, inter-service RPC, Open Banking    |
| **TLS + JWT / OAuth**     | Server cert + bearer token          | Server validates token signature at Layer 7              | Server trusts IdP; bearer token can leak             | User sessions, multi-tenant web APIs             |
| **mTLS + JWT (Combined)** | Transport certs + application token | mTLS establishes trusted tunnel; JWT carries user claims | Defense-in-depth: zero-trust network + granular RBAC | Enterprise microservices, high-assurance finance |
