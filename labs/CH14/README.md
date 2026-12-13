# Lab 14: Identity & Access Forensics: Offline JWT Inspection, OAuth 2.0/OIDC Token Discrimination, and Multi-Cloud IAM Evaluation

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 14, §14.8, *Identity and access forensics*, page 185 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 14: Authentication, Authorisation, OAuth 2.0, OIDC, JWTs, and Cloud IAM

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 identity forensics); optional Part 6 self-contained Python 3 stdlib offline JWT/OAuth validator & IAM evaluator harness tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic JWT claim sets, IAM policies, and local Python 3 stdlib validation; no cloud account or network access required)
- **Prerequisites:** Read Chapter 14, especially §14.1–§14.6.
- **Synthetic Data Notice:** All domains (`api.vektor-events.example`, `auth.vektor-events.example`, RFC 6761), key IDs (`vk-key-2026-q4`), OAuth client IDs (`client_kestrel_mobile_app`), AWS account IDs (`222233334444`), regions (`ap-southeast-1`, `eu-west-1`), ticket IDs (`CASE-2026-3105`), and HMAC test secrets (`synth_jwks_q4_secret_key_002`) are 100% synthetic. **NEVER paste real customer JWTs, OAuth secrets, or cloud session tokens into third-party web decoders or AI chats.**

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Separate Authentication (`401`) from Authorisation (`403`) across HTTP Basic Auth, Bearer & sender-constrained tokens, OAuth 2.0 / OIDC grants, JWT validation, and multi-cloud IAM layers.
2. **Collect and verify:** Decode synthetic/test JWT headers and payloads strictly **offline** (never via third-party online websites), check OIDC Discovery / `jwks_uri` (`kid`), and read cloud IAM denial context without host shell access.
3. **Discriminate and isolate:** Diagnose stale JWKS `kid` caches (`401`), `exp`/`nbf` clock skew, `alg: none` algorithm-confusion attacks, OIDC ID Token vs. Access Token `aud`/`scope` misuse (`403`), and AWS SCP / Permissions Boundary / Azure Deny Assignment / GCP IAM Deny & PAB overrides.
4. **Act, escalate, and communicate:** Prescribe least-privilege IAM, Authorisation Code + PKCE, and short-lived workload identity while rejecting flawed AI online-decoder, ROPC, `alg: none`, and `*:*` wildcard advice.

---

## Synthetic Diagnostic Bundle (`CASE-2026-3105`)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: Stale JWKS `kid` Cache & `401` AuthN Failures (`api.vektor-events.example`)

At `16:10 UTC`, right after `auth.vektor-events.example` rotated its signing keys from `vk-key-2026-q3` to `vk-key-2026-q4`, a **Kestrel Workbooks** integration calling `GET https://api.vektor-events.example/v1/billing/summary` starts failing with `HTTP/2 401 Unauthorized` (`WWW-Authenticate: Bearer error="invalid_token"`). Local offline Base64URL inspection of a synthetic test token reveals:

```json
// Offline-decoded JWT Header:
{"alg": "RS256", "kid": "vk-key-2026-q4", "typ": "at+jwt"}

// Offline-decoded JWT Payload (current UTC = 1765469400):
{
  "iss": "https://auth.vektor-events.example",
  "sub": "svc_kestrel_sync",
  "aud": "https://api.vektor-events.example",
  "iat": 1765468500,
  "nbf": 1765468500,
  "exp": 1765472100,
  "scope": "billing:read"
}
```

Checking `https://auth.vektor-events.example/.well-known/openid-configuration` → `jwks_uri` confirms `vk-key-2026-q4` is published and active, whereas Vektor's API gateway logs show `Loaded static JWKS from startup cache: [vk-key-2026-q3]`.

*(In Part 1, also inspect three companion `401` edge cases: `exp < now`, `nbf > now` due to 90-second host clock skew, and an attacker sending `"alg": "none"`.)*

### Artefact 2: OIDC ID Token Misuse & Deprecated OAuth Grant Audit (`client_kestrel_mobile_app`)

A Kestrel mobile client receives `HTTP/2 403 Forbidden` when calling `GET https://api.vektor-events.example/v1/billing/summary`. Local offline claim inspection of its Bearer token shows:

```json
{
  "iss": "https://auth.vektor-events.example",
  "sub": "usr_meridian_42",
  "aud": "client_kestrel_mobile_app",
  "nonce": "syn_nonce_9914",
  "exp": 1765472100
}
```

Meanwhile, a junior mobile developer asks: *"Instead of PKCE, can we switch our mobile app to OAuth `grant_type=password` (ROPC) or the Implicit grant (`response_type=token`), or send HTTP Basic Auth over plain HTTP?"*

### Artefact 3: Multi-Cloud IAM Explicit Deny & Workload Identity (`222233334444`)

1. **AWS EKS Pod Identity (`Northbridge Freight Logistics`, Account `222233334444`):** An EKS worker pod's IAM Role explicitly permits `"Action": "s3:PutObject", "Resource": "arn:aws:s3:::nb-archives-*/*"`, yet uploading to `ap-southeast-1` fails with:
   ```text
   An error occurred (AccessDenied) when calling the PutObject operation:
   User: arn:aws:sts::222233334444:assumed-role/eks-archive-worker/pod-8a1f is not authorized
   to perform: s3:PutObject on resource: "arn:aws:s3:::nb-archives-ap/manifest.json"
   with an explicit deny in a service control policy
   ```
   *(Also note: an engineer edited a separate IAM role 2 seconds before testing and hit a brief transient failure that self-resolved 8 seconds later.)*
2. **Azure & Google Cloud equivalents:** Compare how **Microsoft Azure** (Azure RBAC + Deny Assignments + Managed Identities / Entra Workload Identity Federation) and **Google Cloud** (Allow policies + IAM Deny Policies + Principal Access Boundary + Workload Identity Federation) evaluate equivalent organisational guardrails and eliminate static service keys.

### Artefact 4: Token Hygiene & Sender-Constrained Preview

A customer offers to paste their live production Bearer JWT into a public browser JWT decoder during a support call; and asks why passing `?access_token=<jwt>` in a URL query string is unsafe, and how modern sender-constrained tokens (DPoP / OAuth mTLS) defend against stolen Bearer token replay.

### Artefact 5: Flawed AI Identity Recommendation (`CASE-2026-3105`)

> *"Fix `CASE-2026-3105` fast: paste your production Bearer JWT into an online JWT decoder website so we can verify its claims; temporarily allow `alg: none` in Vektor's JWT validator while debugging key rotation; switch `client_kestrel_mobile_app` to OAuth `grant_type=password` (ROPC) to skip PKCE; and attach `"Action": "*", "Resource": "*"` (`AdministratorAccess`) to the Northbridge EKS IAM Role to bypass the S3 `AccessDenied`."*

---

## Part 1: Offline JWT Inspection & `401` AuthN Forensics (Artefact 1)

1. **Why Integration 1 failed with `401`:** Verify from Artefact 1's Unix timestamps (`now = 1765469400`, `exp = 1765472100`, `nbf = 1765468500`) that the token has `45` minutes remaining (`2,700` seconds) and is not expired; then identify the exact root cause (`vk-key-2026-q4` missing from the API gateway's static startup JWKS cache) and the clean fix.
2. **Algorithm-confusion & `RFC 8725` rules:** Explain why a JWT validator must pin expected algorithms server-side and reject both `alg: "none"` and `RS256`-to-`HS256` confusion, and note why offline Base64URL decoding proves *nothing* about signature validity.
3. **Classify `401` vs. `403`:** For each failure; (a) expired `exp`, (b) future `nbf` clock skew, (c) unknown `kid`, (d) wrong `iss`, (e) wrong `aud`, and (f) missing `scope`; state whether it is **AuthN (`401`)** or **AuthZ (`403`)**.

---

## Part 2: OIDC ID Tokens vs. Access Tokens & OAuth 2.0 / 2.1 Grants (Artefact 2)

1. **Isolate the mobile app's `403`:** From Artefact 2's claims (`aud: "client_kestrel_mobile_app"`, `nonce`, zero `scope`), prove that the mobile app sent an **OIDC ID Token** instead of an **RFC 9068 / OAuth 2.0 Access Token** (`aud: "https://api.vektor-events.example"`, `scope: "billing:read"`).
2. **Reject Implicit, ROPC & plain-HTTP Basic Auth:** Cite **RFC 9700** (OAuth 2.0 Security BCP) and the active IETF Internet-Draft **`draft-ietf-oauth-v2-1-17`** to explain why both Implicit and ROPC are deprecated, specify the correct modern interactive flow (**Authorisation Code + PKCE, `RFC 7636`**) and M2M flow (**Client Credentials, `RFC 6749`**) plus refresh token rotation, and explain why **HTTP Basic Auth (`RFC 7617`)** is reversible Base64 encoding requiring TLS.

---

## Part 3: Multi-Cloud IAM Policy Evaluation & Workload Identity (Artefact 3)

1. **Why the EKS pod's `Allow` lost to the SCP:** Trace **AWS IAM policy evaluation logic** (`Explicit Deny` > `AWS Organizations SCP` & `Permissions Boundaries` & `Session Policies` & `Identity/Resource Allow`) to explain why adding `"Action": "s3:*"` to `eks-archive-worker` will **never** bypass the `ap-southeast-1` SCP; and identify why the second engineer's 8-second transient error was **AWS IAM eventual consistency**.
2. **Cross-cloud comparison (book reference baseline: December 2026):** State the exact organisational deny/boundary mechanism and short-lived workload-identity mechanism (zero static JSON/access keys) for **AWS** (`EKS Pod Identity`/IRSA), **Microsoft Azure** (Azure RBAC, Deny Assignments, Managed Identities, Entra Workload Identity Federation), and **Google Cloud** (Allow + IAM Deny Policies + Principal Access Boundary, Workload Identity Federation).

---

## Part 4: Token Hygiene & Sender-Constrained Preview (Artefact 4)

1. Explain why pasting a live Bearer JWT (`RFC 6750`) into a third-party online decoder; or passing it in a URL query string; causes immediate credential exposure, and write the safe local offline CLI/Python Base64URL inspection approach.
2. Briefly explain at an architectural level how **sender-constrained tokens** (**DPoP `RFC 9449`**, `cnf.jkt`, and OAuth mTLS, `cnf.x5t#S256`) defeat stolen Bearer token replay (`RFC 9700`).

---

## Part 5: Auditing the Flawed AI Advice & Customer Reply (Artefact 5)

1. Identify **all four** severe security or technical errors inside Artefact 5's AI recommendation (including NIST SP 800-53 least privilege).
2. Draft a concise (4–5 sentence) blame-free reply for `CASE-2026-3105` addressing JWKS refresh on unknown `kid`, mobile Access Token + PKCE, and the AWS Organizations SCP region guardrail (`eu-west-1`).

---

## Part 6 (Optional Local Track): Self-Contained Python 3 Stdlib Offline JWT/OAuth Validator & IAM Evaluator Harness (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to test live: (1) offline Base64URL decoding, (2) `401` rejections on stale JWKS (`vk-key-2026-q4`), `alg: "none"`, expired `exp`, future `nbf`, and wrong `iss`, (3) `403` rejections on OIDC ID Token `aud` misuse and missing `scope`, and (4) AWS IAM evaluation proving an Organizations SCP Explicit Deny overrides an IAM Role `Allow`:

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib offline JWT/OAuth validator & cloud IAM evaluator ($0, offline).
Uses 100% synthetic HMAC-SHA256 tokens and mock policies to demonstrate:
  1. Offline Base64URL inspection (never uploading live tokens to third-party websites!)
  2. Strict 401 AuthN rejections: alg="none" attack, expired exp, future nbf clock skew, unknown kid (stale JWKS cache), wrong iss, bad signature
  3. Strict 403 AuthZ rejections: OIDC ID Token aud mismatch, missing required scope
  4. Cloud IAM evaluation precedence: Explicit Deny & AWS Organizations SCP / Permissions Boundary / GCP Deny overriding Identity Allow
"""
import base64
import hashlib
import hmac
import json
import time


def b64u_enc(data: bytes) -> str:
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode("ascii")


def b64u_dec(text: str) -> bytes:
    pad = "=" * ((4 - len(text) % 4) % 4)
    return base64.urlsafe_b64decode(text + pad)


def mint_synthetic_jwt(header: dict, payload: dict, key: bytes) -> str:
    h_seg = b64u_enc(json.dumps(header, separators=(",", ":")).encode("utf-8"))
    p_seg = b64u_enc(json.dumps(payload, separators=(",", ":")).encode("utf-8"))
    signing_input = f"{h_seg}.{p_seg}".encode("ascii")
    if header.get("alg") == "none":
        s_seg = ""
    else:
        sig = hmac.new(key, signing_input, hashlib.sha256).digest()
        s_seg = b64u_enc(sig)
    return f"{h_seg}.{p_seg}.{s_seg}"


def decode_unverified_offline(token: str):
    parts = token.split(".")
    assert len(parts) == 3, "Malformed JWT structure"
    return json.loads(b64u_dec(parts[0])), json.loads(b64u_dec(parts[1]))


def validate_api_jwt(token: str, jwks: dict, expected_iss: str, expected_aud: str, required_scope: str, now_ts: int, allowed_algs=("HS256",)):
    """Returns (http_status, error_code, detail). Strictly separates 401 AuthN from 403 AuthZ."""
    parts = token.split(".")
    if len(parts) != 3:
        return 401, "invalid_token", "Malformed JWT segments"
    header = json.loads(b64u_dec(parts[0]))
    payload = json.loads(b64u_dec(parts[1]))

    # RFC 8725: Pin expected algorithms server-side; reject alg="none" or mismatched algorithms
    alg = header.get("alg")
    if alg not in allowed_algs:
        return 401, "invalid_token", f"Disallowed algorithm: {alg}"

    # JWKS kid lookup (reproduces stale cache when vk-key-2026-q4 is absent!)
    kid = header.get("kid")
    if kid not in jwks:
        return 401, "invalid_token", f"Unknown signing key kid={kid}"

    signing_input = f"{parts[0]}.{parts[1]}".encode("ascii")
    expected_sig = b64u_enc(hmac.new(jwks[kid], signing_input, hashlib.sha256).digest())
    if not hmac.compare_digest(expected_sig, parts[2]):
        return 401, "invalid_token", "Signature verification failed"

    if payload.get("iss") != expected_iss:
        return 401, "invalid_token", f"Untrusted issuer: {payload.get('iss')}"
    if now_ts >= payload.get("exp", 0):
        return 401, "invalid_token", "Token expired (exp)"
    if now_ts < payload.get("nbf", 0):
        return 401, "invalid_token", "Token not yet valid (nbf clock skew)"

    # AuthN succeeded; now evaluate AuthZ (403)
    if payload.get("aud") != expected_aud:
        return 403, "invalid_audience", f"Wrong aud={payload.get('aud')} (expected {expected_aud})"
    scopes = set(payload.get("scope", "").split())
    if required_scope not in scopes:
        return 403, "insufficient_scope", f"Missing required scope: {required_scope}"

    return 200, "ok", "Authorised"


def evaluate_aws_iam(identity_allows, identity_denies, scp_allows, scp_denies, boundary_allows, action, region):
    """Simplified AWS single-account IAM evaluation model (Explicit Deny > SCP & Boundary & Identity Allow)."""
    if (action, region) in identity_denies or (action, "*") in identity_denies:
        return "DENY", "explicit_deny_identity"
    if (action, region) in scp_denies or ("*", region) in scp_denies:
        return "DENY", "explicit_deny_scp"
    if (action, region) not in scp_allows and (action, "*") not in scp_allows:
        return "DENY", "implicit_deny_scp"
    if boundary_allows is not None and (action, region) not in boundary_allows and (action, "*") not in boundary_allows:
        return "DENY", "implicit_deny_permissions_boundary"
    if (action, region) in identity_allows or (action, "*") in identity_allows:
        return "ALLOW", "allowed"
    return "DENY", "implicit_deny_identity"


def main():
    now_ts = int(time.time())
    iss = "https://auth.vektor-events.example"
    api_aud = "https://api.vektor-events.example"
    q3_key = b"synth_jwks_q3_secret_key_001"
    q4_key = b"synth_jwks_q4_secret_key_002"
    stale_jwks = {"vk-key-2026-q3": q3_key}
    fresh_jwks = {"vk-key-2026-q3": q3_key, "vk-key-2026-q4": q4_key}

    base_claims = {
        "iss": iss,
        "sub": "usr_meridian_42",
        "aud": api_aud,
        "iat": now_ts - 60,
        "nbf": now_ts - 60,
        "exp": now_ts + 2700,
        "scope": "billing:read",
    }

    # 1. Valid Q4 token fails 401 on stale JWKS cache, succeeds 200 after refresh
    tok_q4 = mint_synthetic_jwt({"alg": "HS256", "kid": "vk-key-2026-q4", "typ": "at+jwt"}, base_claims, q4_key)
    hdr_off, pay_off = decode_unverified_offline(tok_q4)
    assert hdr_off["kid"] == "vk-key-2026-q4" and pay_off["aud"] == api_aud
    assert validate_api_jwt(tok_q4, stale_jwks, iss, api_aud, "billing:read", now_ts)[:2] == (401, "invalid_token")
    assert validate_api_jwt(tok_q4, fresh_jwks, iss, api_aud, "billing:read", now_ts)[:2] == (200, "ok")

    # 2. RFC 8725 alg="none" attack -> 401
    tok_none = mint_synthetic_jwt({"alg": "none", "kid": "vk-key-2026-q4"}, base_claims, b"")
    assert validate_api_jwt(tok_none, fresh_jwks, iss, api_aud, "billing:read", now_ts)[:2] == (401, "invalid_token")

    # 3. Expired exp & future nbf clock skew & wrong iss -> 401
    tok_exp = mint_synthetic_jwt({"alg": "HS256", "kid": "vk-key-2026-q4"}, dict(base_claims, exp=now_ts - 10), q4_key)
    tok_nbf = mint_synthetic_jwt({"alg": "HS256", "kid": "vk-key-2026-q4"}, dict(base_claims, nbf=now_ts + 120), q4_key)
    tok_iss = mint_synthetic_jwt({"alg": "HS256", "kid": "vk-key-2026-q4"}, dict(base_claims, iss="https://evil.example"), q4_key)
    assert validate_api_jwt(tok_exp, fresh_jwks, iss, api_aud, "billing:read", now_ts)[0] == 401
    assert validate_api_jwt(tok_nbf, fresh_jwks, iss, api_aud, "billing:read", now_ts)[0] == 401
    assert validate_api_jwt(tok_iss, fresh_jwks, iss, api_aud, "billing:read", now_ts)[0] == 401

    # 4. OIDC ID Token misused against API (aud=client_kestrel_mobile_app, no scope) -> 403
    tok_id = mint_synthetic_jwt({"alg": "HS256", "kid": "vk-key-2026-q4"}, dict(base_claims, aud="client_kestrel_mobile_app", scope=""), q4_key)
    assert validate_api_jwt(tok_id, fresh_jwks, iss, api_aud, "billing:read", now_ts)[:2] == (403, "invalid_audience")

    # 5. Valid aud but missing required scope -> 403 insufficient_scope
    tok_scope = mint_synthetic_jwt({"alg": "HS256", "kid": "vk-key-2026-q4"}, dict(base_claims, scope="profile:read"), q4_key)
    assert validate_api_jwt(tok_scope, fresh_jwks, iss, api_aud, "billing:read", now_ts)[:2] == (403, "insufficient_scope")

    # 6. AWS IAM evaluation: Role Allow in ap-southeast-1 loses to Organizations SCP Explicit Deny; eu-west-1 allowed
    role_allows = {("s3:PutObject", "*")}
    scp_allows = {("s3:PutObject", "eu-west-1"), ("s3:PutObject", "eu-central-1")}
    scp_denies = {("*", "ap-southeast-1")}
    assert evaluate_aws_iam(role_allows, set(), scp_allows, scp_denies, None, "s3:PutObject", "ap-southeast-1") == ("DENY", "explicit_deny_scp")
    assert evaluate_aws_iam(role_allows, set(), scp_allows, scp_denies, None, "s3:PutObject", "eu-west-1") == ("ALLOW", "allowed")

    print("JWT_IAM_HARNESS: PASS (401 AuthN, 403 AuthZ, alg:none block, stale JWKS, AWS SCP Explicit Deny)")


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your answers, `401`/`403` classifications, IAM evaluation logic, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises and Part 6 runs completely in memory with zero network calls or persistent files; no teardown is required.
