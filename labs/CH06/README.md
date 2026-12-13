# Lab 6: TLS Handshake Forensics: Missing Intermediates, Wildcard SANs, Corporate Proxies, mTLS, and ACME/`CAA`

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 6, §6.8, *TLS handshake forensics*, page 81 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 6: TLS, PKI, and Transport Security

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 offline TLS/PKI diagnostics); optional Part 6 local OpenSSL 3.x chain & SAN harness tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic captures plus optional local OpenSSL script; no cloud account required)
- **Prerequisites:** Read Chapter 6, especially §6.1–§6.6.
- **Synthetic Data Notice:** All domains (`portal.northbridge-freight.example`, `api.eu.northbridge-freight.example`, `northbridge-freight.example`, `app.kestrel-saas.example`, RFC 6761), CA names (`Example Public Intermediate R3`, `Northbridge-Corp-Inspection-CA`), ticket IDs (`CASE-2026-1408`), and CLI captures are 100% synthetic. Never paste live customer private keys (`.key`), `.pfx` passwords, or production secrets into lab notes or AI tools.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Locate TLS failures across protocol versions (TLS 1.3 RFC 9846, hardened TLS 1.2 RFC 10015, deprecated SSL 3.0 / TLS 1.0–1.1), X.509 certificate chains, SNI/ALPN, mTLS boundaries, and runtime-specific trust stores.
2. **Collect and verify:** Interpret remote `openssl s_client`, `openssl x509`, and `curl -v` outputs safely without host shell access; never recommending verification bypasses (`curl -k`, `verify=False`, `NODE_TLS_REJECT_UNAUTHORIZED=0`).
3. **Discriminate and isolate:** Separate missing intermediate CAs (`Verify return code: 21`), wildcard `SAN` and SNI mismatches, corporate TLS-intercepting proxies (`Verify return code: 19`), mTLS client-certificate rejections, and ACME/`CAA` renewal blocks.
4. **Act, escalate, and communicate:** Prescribe safe runtime trust-store remediations (`update-ca-certificates`, `REQUESTS_CA_BUNDLE`, `NODE_EXTRA_CA_CERTS`, `keytool`), draft a clear blame-free customer reply, and catch a flawed AI TLS workaround.

---

## Synthetic Diagnostic Bundle (`CASE-2026-1408`)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: Missing Intermediate CA (`portal.northbridge-freight.example`)

After a manual BYOC certificate import onto a legacy Northbridge reverse proxy at `13:05 UTC`, Kestrel Workbooks' Python webhook dispatcher fails with `SSLCertVerificationError: unable to get local issuer certificate`, while Northbridge staff report *"Chrome on our office laptops shows a green padlock!"*

```text
$ openssl s_client -connect portal.northbridge-freight.example:443     -servername portal.northbridge-freight.example -alpn h2,http/1.1 -showcerts </dev/null
CONNECTED(00000003)
depth=0 CN = portal.northbridge-freight.example
verify error:num=20:unable to get local issuer certificate
verify return:1
depth=0 CN = portal.northbridge-freight.example
verify error:num=21:unable to verify the first certificate
verify return:1
---
Certificate chain
 0 s:CN = portal.northbridge-freight.example
   i:C = US, O = Example Trust, CN = Example Public Intermediate R3
---
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
ALPN protocol: h2
Verify return code: 21 (unable to verify the first certificate)
```

### Artefact 2: Wildcard `SAN` & SNI Mismatch (`northbridge-freight.example`)

Northbridge deploys a single wildcard certificate onto a shared cloud edge endpoint. Inspect the X.509 extensions and two failing client checks:

```text
$ openssl x509 -in wildcard_nb.pem -noout -subject -dates -ext subjectAltName
subject=CN = legacy-cn.northbridge-freight.example
notBefore=Nov 15 00:00:00 2026 GMT
notAfter=Jun 01 23:59:59 2027 GMT
X509v3 Subject Alternative Name:
    DNS:*.northbridge-freight.example

# Test 2A: curl -vI https://api.eu.northbridge-freight.example/health
* SSL: no alternative certificate subject name matches target host name 'api.eu.northbridge-freight.example'

# Test 2B: curl -vI https://northbridge-freight.example/
* SSL: no alternative certificate subject name matches target host name 'northbridge-freight.example'

# Test 2C: Legacy Java probe connects to https://198.51.100.44:443 without SNI
* Server certificate: subject=CN = default-fallback.cloud-edge.example
```

### Artefact 3: Corporate TLS-Intercepting Proxy (`dc-ams-01` → `app.kestrel-saas.example`)

Inside `dc-ams-01`, Northbridge's Node.js sync worker fails with `Error: self-signed certificate in certificate chain` (`SELF_SIGNED_CERT_IN_CHAIN`), and a Python monitoring script fails with `CERTIFICATE_VERIFY_FAILED`, even after an admin added the corporate CA to Debian's OS trust store:

```text
# Inside dc-ams-01:
$ openssl s_client -connect app.kestrel-saas.example:443 -servername app.kestrel-saas.example </dev/null
depth=1 O = Northbridge Freight Logistics, CN = Northbridge-Corp-Inspection-CA
verify error:num=19:self-signed certificate in certificate chain
Verify return code: 19 (self-signed certificate in certificate chain)

# External workstation outside dc-ams-01:
$ openssl s_client -connect app.kestrel-saas.example:443 -servername app.kestrel-saas.example </dev/null
depth=2 O = Public Root Trust, CN = Public Root CA G2
depth=1 O = Public Trust, CN = Public Intermediate R3
depth=0 CN = app.kestrel-saas.example
Verify return code: 0 (ok)
```

### Artefact 4: Edge mTLS Client Rejection & ACME / `CAA` Renewal Block

1. **mTLS failure:** Northbridge enables mutual TLS on an **AWS Application Load Balancer** (Verify mode with an S3 Trust Store) for partner B2B webhooks (and runs a mirror endpoint behind **Google Cloud Load Balancing** with `ServerTlsPolicy` and `TrustConfig`). Partner A connects cleanly; Partner B fails during TLS handshake with alert `unknown_ca` / `certificate_expired`.
2. **Managed renewal failure:** Meanwhile, an **AWS Certificate Manager (ACM)** public certificate (`198`-day default lifecycle) and an **ACME** (`HTTP-01` / `DNS-01`) certificate for `billing.northbridge-freight.example` both fail automated renewal. DNS checks show:
   - The ACM DNS validation `CNAME` record was deleted during last month's zone tidy-up.
   - `northbridge-freight.example. IN CAA 0 issue "other-ca.example"` is published at the parent apex.

### Artefact 5: Flawed AI Remediation (`CASE-2026-1408`)

> *"Fix `CASE-2026-1408` in two minutes: set `NODE_TLS_REJECT_UNAUTHORIZED=0` in your Node.js container, pass `verify=False` to Python `requests.post()` (and `-k` to `curl`), and enable TLS 1.0 + static RSA ciphers on the load balancer so older partners never hit handshake errors again."*

---

## Part 1: Missing Intermediate CA Forensics (Artefact 1)

1. **Root cause & browser paradox:** What does `Certificate chain` showing only `0 s:` with `Verify return code: 21` prove? Why did Chrome on office laptops show a green padlock while Kestrel's Python webhook dispatcher failed?
2. **Exact remediation & verification command:** How should Northbridge fix the server bundle (should the Root CA be included or omitted?), and what exact `openssl s_client` flag confirms `Verify return code: 0 (ok)` remotely?
3. **Protocol & ALPN check:** From Artefact 1, confirm which TLS version and ALPN protocol were negotiated, and note why RFC 9846 (TLS 1.3) and RFC 10015 (TLS 1.2 hardening) matter when older enterprise clients hit `handshake_failure`.

---

## Part 2: Wildcard `SAN`, `CN` Deprecation, and SNI Mismatches (Artefact 2)

1. **Why Tests 2A and 2B both failed:** Explain why `DNS:*.northbridge-freight.example` rejects both `api.eu.northbridge-freight.example` (Test 2A) and the bare apex `northbridge-freight.example` (Test 2B), and explain why `CN = legacy-cn.northbridge-freight.example` is ignored under modern hostname verification (`RFC 9525`).
2. **Why Test 2C received `default-fallback.cloud-edge.example`:** Explain the role of the TLS **SNI** extension (`RFC 6066`) on shared cloud IP addresses.
3. **Certificate lifetime trend:** Note the tightening CA/Browser Forum public certificate maximum validity schedule (`200d` → `100d` → `47d`) and why manual calendar renewals fail in cloud operations.

---

## Part 3: Corporate TLS Interception & Runtime Trust Stores (Artefact 3)

1. **Evidence isolation:** How does comparing the internal `dc-ams-01` capture (`Issuer: Northbridge-Corp-Inspection-CA`, code `19`) against the external capture (`code 0`) definitively clear Kestrel Workbooks' edge certificate?
2. **Why Debian's OS store did not fix Python or Node.js:** Name the exact safe trust-store configuration mechanism for each of the four environments below (strictly zero verification bypasses):
   - **Debian/Ubuntu Linux OS**
   - **Python `requests`**
   - **Node.js**
   - **Java (JVM)**
   - **`curl` CLI** (for testing a custom CA without `-k`)

---

## Part 4: mTLS, Revocation, and ACME / Cloud Certificate Lifecycles (Artefact 4)

1. **mTLS triage:** What two edge-side checks isolate Partner B's `unknown_ca` / `certificate_expired` failure on AWS ALB (`Verify` mode) and Google Cloud Load Balancing (`ServerTlsPolicy` / `TrustConfig`)?
2. **Revocation trade-offs:** Contrast CRLs, live OCSP, **OCSP Stapling**, and short-lived automated certificates.
3. **Managed renewal & `CAA`:** Explain why deleting the ACM DNS validation `CNAME` (alongside AWS's 2027 email-validation deprecation) and publishing `CAA 0 issue "other-ca.example"` broke renewal, and contrast how **Azure Key Vault** (`80%` autorotation) and **Google Cloud Certificate Manager** (DNS Authorization) automate zero-downtime lifecycles.

---

## Part 5: Auditing the Flawed AI Remediation & Customer Reply (Artefact 5)

1. Identify **all three** security or technical violations in Artefact 5's AI suggestion.
2. Draft a concise (4–5 sentence) blame-free reply to Northbridge for `CASE-2026-1408` addressing both the missing intermediate on `portal.northbridge-freight.example` and the corporate inspection CA in `dc-ams-01` using safe trust-store settings.

---

## Part 6 (Optional Local Track): Local OpenSSL 3.x Chain & Wildcard SAN Verification (`[TESTED-LOCAL]`)

Run the self-contained `$0` offline script below on any Linux/macOS host with OpenSSL 3.x to generate a temporary synthetic Root → Intermediate → Leaf chain, reproduce `Verify error 20/21` (missing intermediate) and a multi-level wildcard `SAN` rejection, and clean up automatically via `trap`:

```bash
#!/usr/bin/env bash
# Optional local OpenSSL 3.x PKI chain & SAN verification lab ($0, offline, RFC 6761 .example names)
set -euo pipefail

WORKDIR="$(mktemp -d)"
trap 'rm -rf "${WORKDIR}"' EXIT

# 1. Generate synthetic Root CA -> Intermediate CA -> Leaf cert (with SAN)
openssl req -x509 -newkey rsa:2048 -nodes -days 2 \
  -keyout "${WORKDIR}/root.key" -out "${WORKDIR}/root.pem" \
  -subj "/CN=Example Synthetic Root CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" 2>/dev/null

openssl req -new -newkey rsa:2048 -nodes \
  -keyout "${WORKDIR}/int.key" -out "${WORKDIR}/int.csr" \
  -subj "/CN=Example Public Intermediate R3" 2>/dev/null

cat > "${WORKDIR}/int.ext" <<'EOF'
basicConstraints=critical,CA:TRUE,pathlen:0
keyUsage=critical,keyCertSign,cRLSign
EOF

openssl x509 -req -in "${WORKDIR}/int.csr" -CA "${WORKDIR}/root.pem" -CAkey "${WORKDIR}/root.key" \
  -CAcreateserial -out "${WORKDIR}/int.pem" -days 2 -extfile "${WORKDIR}/int.ext" 2>/dev/null

openssl req -new -newkey rsa:2048 -nodes \
  -keyout "${WORKDIR}/leaf.key" -out "${WORKDIR}/leaf.csr" \
  -subj "/CN=portal.northbridge-freight.example" 2>/dev/null

cat > "${WORKDIR}/leaf.ext" <<'EOF'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:portal.northbridge-freight.example,DNS:*.northbridge-freight.example
EOF

openssl x509 -req -in "${WORKDIR}/leaf.csr" -CA "${WORKDIR}/int.pem" -CAkey "${WORKDIR}/int.key" \
  -CAcreateserial -out "${WORKDIR}/leaf.pem" -days 2 -extfile "${WORKDIR}/leaf.ext" 2>/dev/null

echo "--- 1. Inspect SAN & validity dates ---"
openssl x509 -in "${WORKDIR}/leaf.pem" -noout -subject -issuer -dates -ext subjectAltName

echo "--- 2. Verify leaf WITHOUT intermediate (reproduces Verify error 20/21) ---"
if openssl verify -CAfile "${WORKDIR}/root.pem" "${WORKDIR}/leaf.pem" 2>&1; then
  echo "UNEXPECTED PASS"; exit 1
else
  echo "Expected failure without intermediate CA confirmed."
fi

echo "--- 3. Verify leaf WITH intermediate + hostname checks ---"
openssl verify -CAfile "${WORKDIR}/root.pem" -untrusted "${WORKDIR}/int.pem" \
  -verify_hostname portal.northbridge-freight.example "${WORKDIR}/leaf.pem"

echo "--- 4. Verify multi-level subdomain fails wildcard SAN (RFC 9525) ---"
if openssl verify -CAfile "${WORKDIR}/root.pem" -untrusted "${WORKDIR}/int.pem" \
  -verify_hostname api.eu.northbridge-freight.example "${WORKDIR}/leaf.pem" 2>&1; then
  echo "UNEXPECTED PASS"; exit 1
else
  echo "Expected wildcard depth mismatch confirmed."
fi
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your answers, runtime trust-store commands, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises requiring no cleanup; Part 6 cleans its temporary `mktemp -d` directory automatically on exit.
