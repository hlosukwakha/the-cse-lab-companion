# Lab 6 Answer Key & Rubric: TLS Handshake Forensics, PKI Chains, and Runtime Trust Stores

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 6, §6.8, *TLS handshake forensics*, page 81.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Capture SNI-specific leaf and intermediates, verification code, validity dates and SANs with approved trust roots. Code 21 is consistent with chain-building failure but does not by itself identify the missing certificate.
2. A wildcard covers one leftmost label, not api.eu.northbridge-freight.example. Server chain/hostname validation differs from the edge rejecting a client certificate in mTLS; check client trust policy and validity.
3. Compare direct versus authorised inspected path and identify the issuer and exact runtime trust store. Trust an approved corporate CA only under policy; do not turn off validation.
4. Check certificate manager status, DNS validation records, CAA, expiration and renewal logs. Stage the complete chain and verify hostname and trust before cutover.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 6: TLS, PKI, and Transport Security

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; optional Part 6 OpenSSL script `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Missing Intermediate CA Forensics (Artefact 1)

### 1. Root Cause & Browser Paradox

- **What the capture proves:** `Certificate chain` contains only `0 s:CN = portal.northbridge-freight.example` signed by `Example Public Intermediate R3`, and OpenSSL terminates with **`Verify return code: 21 (unable to verify the first certificate)`** [[125](../../REFERENCES.md#reference-125)]. The server failed to send the required **Intermediate CA** certificate in its TLS handshake (RFC 5280) [[121](../../REFERENCES.md#reference-121), [123](../../REFERENCES.md#reference-123)].
- **Why Chrome worked while Python failed:** Clients ship only with trusted Root CAs; not every Intermediate CA [[123](../../REFERENCES.md#reference-123)]. Desktop browsers mask missing intermediates by caching previously seen intermediates or fetching Authority Information Access (AIA) URLs automatically, whereas strict API clients (`curl`, Python `requests`, Go, Java) validate only the chain presented on the wire [[107](../../REFERENCES.md#reference-107), [106](../../REFERENCES.md#reference-106), [123](../../REFERENCES.md#reference-123)].

### 2. Server Fix & Remote Verification

- **Fix:** Upload the **full certificate chain** (leaf certificate followed by all required intermediate CA certificates, omitting the self-signed Root CA) onto Northbridge's reverse proxy [[121](../../REFERENCES.md#reference-121), [123](../../REFERENCES.md#reference-123)].
- **Verification command:** Run `openssl s_client -connect portal.northbridge-freight.example:443 -servername portal.northbridge-freight.example -showcerts -verify_return_error </dev/null` and confirm both `0 s:` (leaf) and `1 s:` (intermediate) appear with **`Verify return code: 0 (ok)`** [[125](../../REFERENCES.md#reference-125)].

### 3. Protocol & ALPN Check

- Artefact 1 negotiated **TLS 1.3** (`TLSv1.3`, `TLS_AES_256_GCM_SHA384`, standardised in **RFC 9846**, July 2026) and **ALPN `h2`** (HTTP/2, **RFC 7301**) [[113](../../REFERENCES.md#reference-113), [118](../../REFERENCES.md#reference-118)].
- Older enterprise clients fail with `handshake_failure` or `protocol_version` when endpoints enforce TLS 1.3 or hardened TLS 1.2 (**RFC 10015**, July 2026, deprecating static RSA and non-ephemeral FFDH) and prohibit deprecated SSL 3.0 (**RFC 7568**) and TLS 1.0/1.1 (**RFC 8996**) [[114](../../REFERENCES.md#reference-114), [115](../../REFERENCES.md#reference-115), [116](../../REFERENCES.md#reference-116)].

---

## Part 2: Worked Solutions: Wildcard `SAN`, `CN` Deprecation & SNI (Artefact 2)

### 1. Why Tests 2A & 2B Failed (RFC 9525)

- **RFC 9525** (which obsoleted RFC 6125) requires TLS clients to match service identity strictly against the **`Subject Alternative Name (SAN)`** extension; ignoring the deprecated Subject `CN` (`legacy-cn.northbridge-freight.example`) [[122](../../REFERENCES.md#reference-122)].
- A wildcard `SAN` (`DNS:*.northbridge-freight.example`) matches **only a single left-most DNS label** (`portal.northbridge-freight.example`):
  - **Test 2A (`api.eu.northbridge-freight.example`):** Rejected because the wildcard `*` cannot span two labels (`api.eu`) [[122](../../REFERENCES.md#reference-122)].
  - **Test 2B (`northbridge-freight.example`):** Rejected because a wildcard does **not** match the bare zone apex (fix by adding `DNS:northbridge-freight.example` alongside `DNS:*.northbridge-freight.example` in `SAN`) [[122](../../REFERENCES.md#reference-122)].

### 2. Why Test 2C Returned the Fallback Certificate (SNI)

Cloud load balancers and CDNs host many domains on shared IP addresses and rely on the **Server Name Indication (SNI, RFC 6066)** extension in `ClientHello` to select the right certificate [[117](../../REFERENCES.md#reference-117)]. Connecting directly to raw IP `198.51.100.44` without sending an SNI hostname forces the edge to serve its default fallback certificate (`default-fallback.cloud-edge.example`) [[117](../../REFERENCES.md#reference-117)].

### 3. Shrinking Certificate Lifetimes

Under CA/Browser Forum schedules (book reference baseline: December 2026), public certificate maximum validity is compressing from **`200` days → `100` days → `47` days** [[109](../../REFERENCES.md#reference-109)] (with AWS ACM using a `198`-day default public lifecycle [[110](../../REFERENCES.md#reference-110)]), making manual spreadsheet renewals operationally unsustainable and mandating automation.

---

## Part 3: Worked Solutions: Corporate TLS Interception & Runtime Trust Stores (Artefact 3)

### 1. Clearing Kestrel Workbooks' Edge Certificate

The external capture against `app.kestrel-saas.example` returns `Verify return code: 0 (ok)` signed by a public CA, proving Kestrel's server certificate and chain are completely valid. The `dc-ams-01` capture shows `Issuer: CN = Northbridge-Corp-Inspection-CA` (`Verify return code: 19: self-signed certificate in certificate chain`) [[125](../../REFERENCES.md#reference-125)], confirming an internal corporate proxy is intercepting and re-signing outbound HTTPS.

### 2. Safe Trust-Store Configuration by Runtime (Zero Verification Bypasses!)

| Environment | Why OS Store Alone Fails / Safe Remediation | Prohibited Anti-Pattern |
|---|---|---|
| **Debian/Ubuntu Linux OS** [[126](../../REFERENCES.md#reference-126)] | Copy PEM CA (`.crt`) into `/usr/local/share/ca-certificates/` and run `sudo update-ca-certificates` to rebuild `/etc/ssl/certs/ca-certificates.crt`. | Manually editing system symlinks or ignoring CA errors. |
| **Python `requests`** [[107](../../REFERENCES.md#reference-107)] | Reads bundled `certifi` by default, ignoring the Linux OS store; set `REQUESTS_CA_BUNDLE=/path/to/combined-ca-bundle.pem` (or `verify="/path/to/ca.pem"`). | `verify=False` |
| **Node.js** [[108](../../REFERENCES.md#reference-108)] | Uses compiled-in Mozilla roots by default; append corporate CA cleanly via `NODE_EXTRA_CA_CERTS=/path/to/northbridge-corp-ca.pem`. | `NODE_TLS_REJECT_UNAUTHORIZED=0` |
| **Java (JVM)** [[127](../../REFERENCES.md#reference-127)] | Reads JVM `cacerts` rather than Linux OS store; import CA with `keytool -importcert` into `cacerts` or a custom `-Djavax.net.ssl.trustStore`. | Custom `TrustManager` accepting all certificates |
| **`curl` CLI** [[106](../../REFERENCES.md#reference-106)] | Test private/proxy CAs explicitly via `curl -v --cacert /path/to/northbridge-corp-ca.pem https://app.kestrel-saas.example`. | `curl -k` / `--insecure` |

---

## Part 4: Worked Solutions: mTLS, Revocation & Managed Lifecycles (Artefact 4)

### 1. Edge mTLS Triage

- **AWS ALB (`Verify` mode)** validates client certificates against an S3-backed **Trust Store** [[119](../../REFERENCES.md#reference-119)]; **Google Cloud Load Balancing** validates client certificates via **`ServerTlsPolicy`** referencing a Certificate Manager **`TrustConfig`** [[120](../../REFERENCES.md#reference-120)].
- **Two discriminating checks for Partner B:** (1) Inspect Partner B's client certificate `Not After` date and full client chain (missing client intermediate or expired leaf causes `certificate_expired`/`unknown_ca`); (2) verify Partner B's issuing CA is uploaded and active in the ALB Trust Store or GCP `TrustConfig` (and confirm whether Partner B's client certificate was revoked).

### 2. Revocation Trade-Offs

- **CRLs (RFC 5280):** Static signed lists of revoked serial numbers that can grow large and lag between updates [[121](../../REFERENCES.md#reference-121)].
- **Live OCSP (RFC 6960):** Real-time responder queries per handshake, adding client latency, privacy leakage, and soft-fail weaknesses [[124](../../REFERENCES.md#reference-124)].
- **OCSP Stapling (RFC 6066):** Server caches and attaches the CA's signed OCSP response directly in the TLS handshake, eliminating client-to-CA round trips [[117](../../REFERENCES.md#reference-117)].
- **Short-lived automated certs:** Drastically narrow exposure windows without relying on fragile revocation infrastructure [[123](../../REFERENCES.md#reference-123)].

### 3. Automated Renewals, `CAA`, and Cloud Certificate Managers

- **Why ACM & ACME failed:** Deleting the AWS ACM DNS validation `CNAME` breaks automated domain re-validation (and AWS is deprecating email validation in 2027, making persistent DNS validation records mandatory) [[110](../../REFERENCES.md#reference-110)]. Simultaneously, the parent `CAA 0 issue "other-ca.example"` record (RFC 8659) is inherited by `billing.northbridge-freight.example`, forbidding any unlisted CA from issuing via ACME (RFC 8555) until authorised [[99](../../REFERENCES.md#reference-99), [111](../../REFERENCES.md#reference-111)].
- **Azure & GCP automated lifecycles:** **Azure Key Vault** triggers automated renewal policies (typically at **`80%`** of lifetime) to stay ahead of tightening CA/B Forum validity caps [[109](../../REFERENCES.md#reference-109)]; **Google Cloud Certificate Manager** supports pre-provisioned **DNS Authorization** so wildcard and migration certificates issue cleanly before load-balancer cutover [[112](../../REFERENCES.md#reference-112)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Three Security/Technical Violations Caught in Artefact 5

1. **Disables TLS authentication globally:** `NODE_TLS_REJECT_UNAUTHORIZED=0`, `verify=False`, and `curl -k` defeat certificate verification and expose credentials to silent MitM interception [[108](../../REFERENCES.md#reference-108), [107](../../REFERENCES.md#reference-107), [106](../../REFERENCES.md#reference-106)].
2. **Re-enables deprecated insecure crypto:** TLS 1.0 (RFC 8996) and static RSA ciphers in TLS 1.2 (RFC 10015) are formally deprecated and completely unrelated to X.509 trust-chain errors [[116](../../REFERENCES.md#reference-116), [114](../../REFERENCES.md#reference-114)].
3. **Ignores root causes:** Fails to fix the missing intermediate CA on `portal.northbridge-freight.example` or configure safe trust-store variables (`NODE_EXTRA_CA_CERTS`, `REQUESTS_CA_BUNDLE`) for `Northbridge-Corp-Inspection-CA` [[121](../../REFERENCES.md#reference-121), [108](../../REFERENCES.md#reference-108), [107](../../REFERENCES.md#reference-107)].

### 2. Model Customer Reply (`CASE-2026-1408`)

> *"Hi Northbridge team: we isolated both TLS issues in `CASE-2026-1408` via `openssl s_client`. First, `portal.northbridge-freight.example` is serving only the leaf certificate without its intermediate CA (`Verify return code: 21`), which browsers mask via caching while Python webhook clients reject strictly; uploading the full certificate chain (leaf + intermediate, without the root) is the proposed correction; verify webhook delivery after deployment. Second, outbound calls from `dc-ams-01` to `app.kestrel-saas.example` receive a certificate issued by `Northbridge-Corp-Inspection-CA` (external verification against Kestrel returns `0 (ok)`). Rather than disabling TLS verification, please supply your corporate CA safely via `NODE_EXTRA_CA_CERTS` (Node.js) and `REQUESTS_CA_BUNDLE` (Python); or exempt `app.kestrel-saas.example` from proxy TLS inspection; and reply once the full chain is deployed so we can re-verify together."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Separates TLS 1.3 (RFC 9846) / hardened TLS 1.2 (RFC 10015) / deprecated protocols, X.509 chains, SNI/ALPN, mTLS, and runtime trust stores accurately. | Assumes updating `/etc/ssl/certs` automatically fixes Python `requests`, Node.js, and Java. |
| **2. Collect & Verify** | Reads `openssl s_client` depth/return codes (`21` vs. `19` vs. `0`) and `openssl x509` `SAN` outputs without requiring SSH or recommending `curl -k`. | Trusts browser green padlock alone or uses `-k` as a diagnostic workaround in production. |
| **3. Discriminate & Isolate** | Explains missing intermediates, single-label wildcard `SAN` limits (RFC 9525), SNI fallback, corporate TLS interception, mTLS `TrustConfig`/Trust Store checks, and `CAA`/ACM `CNAME` renewal blocks. | Blames Kestrel's edge certificate for an internal proxy CA or thinks `*.domain.example` matches the apex or two-level subdomains. |
| **4. Act, Escalate & Communicate** | Rejects all 3 AI errors (`NODE_TLS_REJECT_UNAUTHORIZED=0`, `verify=False`, TLS 1.0) and delivers safe trust-store fixes in a clear, blame-free reply. | Accepts any verification-disable flag or downgrades TLS protocol versions to "fix" trust-chain errors. |
