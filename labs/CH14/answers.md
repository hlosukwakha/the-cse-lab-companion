# Lab 14 Answer Key & Rubric: Offline JWT Forensics, OAuth 2.0/OIDC Grants, and Multi-Cloud IAM Evaluation

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 14, §14.8, *Identity and access forensics*, page 185.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Remaining validity = 2,700 s (45 min); nbf is 900 s in the past. Unknown kid is a key discovery issue, not expiry. Refresh trusted JWKS with bounded caching, verify clock and signature.
2. ID token authenticates a client session; access token is for a resource server. Verify configured issuer, intended audience, signature/algorithm, expiry and relevant scopes/token profile; do not assume every access token is JWT.
3. Evaluate identity grants, applicable resource policies, permission boundary, session policy and SCP; explicit deny overrides allow. Trace the precise action/resource/condition.
4. Send redacted claim metadata, key ID, correlation ID, policy decision and timestamp to identity owner. Never include a raw token or wildcard policy.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 14: Authentication, Authorisation, OAuth 2.0, OIDC, JWTs, and Cloud IAM

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; optional Part 6 Python 3 offline JWT/IAM harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Offline JWT Inspection & `401` AuthN Forensics (Artefact 1)

### 1. Root Cause of Integration 1's `401`

- **Timestamp verification:** `exp (1765472100) - now (1765469400) = 2,700 seconds` (**`45` minutes** remaining) and `now >= nbf (1765468500)`; so the token is valid and unexpired [[267](../../REFERENCES.md#reference-267), [276](../../REFERENCES.md#reference-276)].
- **Root cause & fix:** `https://auth.vektor-events.example/.well-known/openid-configuration` → `jwks_uri` publishes `vk-key-2026-q4`, but Vektor's API gateway loaded JWKS statically on startup (`[vk-key-2026-q3]`) and never refreshed when an unknown `kid` arrived [[274](../../REFERENCES.md#reference-274), [268](../../REFERENCES.md#reference-268)]. Configure the gateway's JWKS client to refresh dynamically (rate-limited) upon seeing an unknown `kid` [[274](../../REFERENCES.md#reference-274), [268](../../REFERENCES.md#reference-268)].

### 2. RFC 8725 Algorithm Pinning & Offline Decoding Limits

Under **RFC 8725 (*JWT Best Current Practices*)**, resource servers must strictly pin expected algorithms from server configuration rather than trusting the token's `alg` header; rejecting `alg: "none"` and blocking `RS256`-vs-`HS256` confusion attacks [[277](../../REFERENCES.md#reference-277)]. Decoding Base64URL locally reveals claims for triage, **but proves nothing about cryptographic authenticity** until the signature is verified against the trusted JWKS [[267](../../REFERENCES.md#reference-267), [268](../../REFERENCES.md#reference-268)].

### 3. `401` (AuthN) vs. `403` (AuthZ) Classification

- **`401` Authentication failures:** (a) expired `exp`, (b) future `nbf` clock skew, (c) unknown `kid` / signature failure, (d) untrusted `iss` [[266](../../REFERENCES.md#reference-266), [267](../../REFERENCES.md#reference-267), [268](../../REFERENCES.md#reference-268)].
- **`403` Authorisation failures:** (e) wrong `aud` (audience), (f) missing required `scope`/`scp` [[266](../../REFERENCES.md#reference-266), [276](../../REFERENCES.md#reference-276)].

---

## Part 2: Worked Solutions: OIDC ID Tokens vs. Access Tokens & OAuth 2.0/2.1 (Artefact 2)

1. **ID Token vs. Access Token misuse:** The presence of `aud: "client_kestrel_mobile_app"` and `nonce` (with no API `scope`) proves the mobile app sent an **OIDC ID Token** (meant strictly for the client app to confirm user login) to a resource API [[274](../../REFERENCES.md#reference-274), [275](../../REFERENCES.md#reference-275)]. Update the client to request a scoped **Access Token** targeting `aud: "https://api.vektor-events.example"` with `scope: "billing:read"` (validated per **RFC 9068** when JWT-formatted) [[274](../../REFERENCES.md#reference-274), [275](../../REFERENCES.md#reference-275), [276](../../REFERENCES.md#reference-276)].
2. **Modern OAuth 2.0/2.1 grant rules & HTTP Basic Auth:**
   - **RFC 9700** (*OAuth 2.0 Security BCP*) and the active IETF Internet-Draft **`draft-ietf-oauth-v2-1-17`** (OAuth 2.1, updated October 2026; not yet a finalised RFC) formally **deprecate both Implicit (`response_type=token`) and ROPC (`grant_type=password`)** [[262](../../REFERENCES.md#reference-262), [272](../../REFERENCES.md#reference-272)].
   - Use **Authorisation Code + PKCE (`RFC 7636`)** for interactive mobile/SPA logins (paired with **refresh token rotation** & reuse detection for public clients) and **Client Credentials (`RFC 6749`)** for M2M services [[271](../../REFERENCES.md#reference-271), [273](../../REFERENCES.md#reference-273), [262](../../REFERENCES.md#reference-262)].
   - **HTTP Basic Auth (`RFC 7617`)** uses reversible Base64 encoding (not encryption) and strictly requires TLS; never plain HTTP [[269](../../REFERENCES.md#reference-269)].

---

## Part 3: Worked Solutions: Multi-Cloud IAM Evaluation & Workload Identity (Artefact 3)

### 1. AWS IAM Policy Evaluation & Eventual Consistency (`222233334444`)

Under **AWS IAM Policy Evaluation Logic**, an action requires an `Allow` in identity/resource policies **and** must pass **AWS Organizations SCPs**, **Permissions Boundaries**, and **Session Policies**; and an **Explicit Deny anywhere always wins** [[263](../../REFERENCES.md#reference-263), [22](../../REFERENCES.md#reference-22)]. Because an Organizations SCP explicitly denies `ap-southeast-1`, adding `"Action": "s3:*"` (or `*:*`) to `eks-archive-worker` will never allow the upload; target the approved `eu-west-1` bucket (using **EKS Pod Identity** or IRSA) [[278](../../REFERENCES.md#reference-278), [22](../../REFERENCES.md#reference-22)]. The second engineer's 8-second self-resolving failure reflects documented **AWS IAM eventual consistency** after policy/role updates [[33](../../REFERENCES.md#reference-33)].

### 2. Cross-Cloud Guardrail & Workload Identity Comparison (Dec 2026)

| Cloud Provider | Deny / Boundary Guardrails | Short-Lived Workload Identity (Zero Static Keys) |
|---|---|---|
| **AWS** [[263](../../REFERENCES.md#reference-263), [278](../../REFERENCES.md#reference-278), [22](../../REFERENCES.md#reference-22)] | Explicit Deny, AWS Organizations **SCPs**, **Permissions Boundaries**, **Session Policies**, ABAC. | **IAM Roles / STS**, **EKS Pod Identity**, **IRSA**. |
| **Microsoft Azure** [[279](../../REFERENCES.md#reference-279), [264](../../REFERENCES.md#reference-264), [280](../../REFERENCES.md#reference-280)] | Additive **Azure RBAC** overridden by **Azure Deny Assignments**. | **System-/User-assigned Managed Identities**, **Microsoft Entra Workload Identity Federation**. |
| **Google Cloud** [[265](../../REFERENCES.md#reference-265), [281](../../REFERENCES.md#reference-281)] | Additive Allow policies overridden by **IAM Deny Policies** and constrained by **Principal Access Boundary (PAB)**. | **Service Account impersonation**, **Workload Identity Federation**. |

---

## Part 4: Worked Solutions: Token Hygiene & Sender-Constrained Preview (Artefact 4)

1. **Why live Bearer JWTs must stay offline:** Under **RFC 6750**, anyone holding a **Bearer Token** can invoke APIs as that caller; pasting a live JWT into a third-party online decoder transmits an active credential to an external service, and putting tokens in URL query strings leaks them into browser history, proxies, and `Referer` headers [[266](../../REFERENCES.md#reference-266), [262](../../REFERENCES.md#reference-262)]. Decode only locally offline via Python/CLI (`base64.urlsafe_b64decode`) and share strictly redacted claim summaries (`iss`, `aud`, `kid`, `exp`, `scope`) [[267](../../REFERENCES.md#reference-267)].
2. **Sender-constrained preview:** **RFC 9700** recommends sender-constrained tokens; cryptographically binding tokens to a client key via **DPoP (`RFC 9449`, `cnf.jkt`)** or **OAuth mTLS (`cnf.x5t#S256`)** so stolen tokens cannot be replayed without the client's private key [[262](../../REFERENCES.md#reference-262), [270](../../REFERENCES.md#reference-270)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Four Severe Errors Caught in Artefact 5

1. **Leaks live production Bearer JWTs:** Third-party web decoders expose active credentials and PII [[266](../../REFERENCES.md#reference-266), [267](../../REFERENCES.md#reference-267)].
2. **Introduces critical authentication bypass:** Accepting `alg: "none"` directly violates **RFC 8725** and lets anyone forge unsigned admin tokens [[277](../../REFERENCES.md#reference-277)].
3. **Recommends deprecated insecure OAuth grant:** `grant_type=password` (ROPC) is formally deprecated by **RFC 9700** (and removed in OAuth 2.1 draft `draft-ietf-oauth-v2-1-17`); use Authorisation Code + **PKCE** (`RFC 7636`) [[262](../../REFERENCES.md#reference-262), [272](../../REFERENCES.md#reference-272), [273](../../REFERENCES.md#reference-273)].
4. **Violates least privilege & fails against SCPs:** Wildcard `"Action": "*", "Resource": "*"` breaches **NIST SP 800-53** least privilege [[54](../../REFERENCES.md#reference-54)] and still loses to an AWS Organizations SCP Explicit Deny [[263](../../REFERENCES.md#reference-263), [22](../../REFERENCES.md#reference-22)].

### 2. Model Customer Reply (`CASE-2026-3105`)

> *"Hi team: we isolated all three identity issues in `CASE-2026-3105` from your redacted claim summaries and AWS logs (thank you for keeping raw signed tokens out of tickets and off online decoders). First, for the `401` errors after key rotation, `vk-key-2026-q4` is active in `jwks_uri`, and our API team is enabling automatic JWKS cache refresh on unknown `kid`s now. Second, the mobile app's `403` happened because it sent an OIDC ID Token (`aud: client_kestrel_mobile_app`) instead of a resource Access Token; requesting an API Access Token (`aud: https://api.vektor-events.example`, `scope: billing:read`) via Authorisation Code + PKCE will clear that cleanly. Third, Northbridge's EKS pod hit an AWS Organizations **SCP Explicit Deny** blocking `ap-southeast-1`; adding broader permissions to the pod role will not override an SCP, so targeting your approved `eu-west-1` bucket (or requesting an exception from Cloud Governance) is the right fix. Let us know once the mobile token request and EU bucket upload are tested!"*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Rigorously separates `401` (AuthN) from `403` (AuthZ), ID Tokens from Access Tokens, modern OAuth 2.0/2.1 grants from deprecated Implicit/ROPC, and AWS/Azure/GCP IAM models without false equivalence. | Treats OIDC ID Tokens as API Bearer tokens or equates AWS SCPs with simple IAM role policies. |
| **2. Collect & Verify** | Inspects JWT claims strictly **offline** via local Base64URL decoding, checks `.well-known/openid-configuration` + `jwks_uri`, reads AWS `explicit deny in a service control policy`, and runs Part 6 harness PASS. | Pastes a live JWT into a third-party website or puts Bearer tokens in URL query parameters. |
| **3. Discriminate & Isolate** | Verifies `2,700 s` remaining `exp`, isolates stale JWKS `kid` cache, rejects `alg: none` (RFC 8725), traces ID Token `aud` mismatch, and explains AWS SCP Explicit Deny + eventual consistency. | Blames the IdP for a gateway JWKS cache bug or recommends rotating/broadening role policies to beat an SCP. |
| **4. Act, Escalate & Communicate** | Rejects all 4 AI hazards (online decoder, `alg: none`, ROPC, `*:*` wildcard) per NIST SP 800-53 & RFC 9700, and writes a clear blame-free reply. | Suggests attaching `AdministratorAccess` (`*:*`) or switching to ROPC to debug faster. |
