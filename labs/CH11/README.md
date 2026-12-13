# Lab 11: Wire-Level HTTP & REST Forensics: `Idempotency-Key`, RFC 9457 `429` Storms, Cursor Pagination, and Secret-Safe `curl`

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 11, §11.8, *HTTP retries and pagination*, page 146 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 11: HTTP, REST APIs, and Wire-Level Debugging

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 wire-level forensics); optional Part 6 self-contained Python 3 stdlib mock REST server harness tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic HTTP traces plus self-contained local loopback Python 3 mock API; no cloud account or external network access required)
- **Prerequisites:** Read Chapter 11, especially §11.1–§11.6.
- **Synthetic Data Notice:** All endpoints (`api.vektor-events.example`, RFC 6761), customer names (**Apex Fleet IoT**), ticket IDs (`CASE-2026-2510`), request IDs (`req_vk_88410a9f`), charge IDs (`chg_901`–`chg_903`), UUIDs (`7c9e6679-7425-40de-944b-e07fc1f90ae7`), and tokens (`SYNTH_VEKTOR_TOKEN_001`) are 100% synthetic. Never pass live API keys on the `curl` command line or paste raw `Authorization` headers into tickets.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Locate API integration faults across RFC 3986 URI syntax, HTTP/1.1/2/3 transport framing, method idempotency (`GET`/`PUT`/`DELETE` vs. `POST`/`PATCH`), rate limits, pagination semantics, and request correlation IDs.
2. **Collect and verify:** Capture minimal reproducible wire-level HTTP evidence safely using `curl -K -` (avoiding argv/history token leaks), Postman Vault, and Bruno, while harvesting exact multi-cloud correlation headers.
3. **Discriminate and isolate:** Diagnose unkeyed `POST` triple-charging, synchronised `429` retry storms (RFC 6585 + RFC 9457 Problem Details + `Retry-After` / `RateLimit`), `offset=80000` pagination drift/timeouts, and URI `#` fragment / double-encoding bugs.
4. **Act, escalate, and communicate:** Prescribe `Idempotency-Key` replay protection, bounded exponential backoff with jitter, keyset/cursor pagination, and blame-free customer guidance while rejecting a flawed AI retry/`curl` script.

---

## Synthetic Diagnostic Bundle (`CASE-2026-2510`, Vektor Telemetry & Billing API)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: Triple-Charged Unkeyed `POST /v1/billing/charges` (`Apex Fleet IoT`)

During a 90-second upstream timeout blip at `11:02 UTC`, **Apex Fleet IoT's** Python billing worker timed out after `5 s` and retried `POST /v1/billing/charges` three times, creating three separate charges (`chg_901`, `chg_902`, `chg_903`):

```http
# Request 1 (11:02:01Z) — timed out on client at 11:02:06Z, server committed chg_901 at 11:02:07Z
POST /v1/billing/charges HTTP/2
Host: api.vektor-events.example
Content-Type: application/json
(No Idempotency-Key header!)

{"account_id":"acct_apex_14","amount_cents":4900,"currency":"EUR"}

# Request 2 (11:02:07Z) -> 201 Created {"id":"chg_902"} (No Idempotency-Key!)
# Request 3 (11:02:13Z) -> 201 Created {"id":"chg_903"} (No Idempotency-Key!)
```

### Artefact 2: `429 Too Many Requests` Retry Storm & RFC 9457 Problem Details

Immediately after the blip, `200` Apex Fleet ingestion workers retried every `1.0` second on a fixed loop (`0` jitter) and hit a 20-minute wall of `429` responses:

```http
HTTP/2 429
content-type: application/problem+json
retry-after: 12
ratelimit-policy: "ingest";q=1000;w=60
ratelimit: "ingest";r=0;t=12
x-vektor-request-id: req_vk_88410a9f

{
  "type": "https://api.vektor-events.example/problems/rate-limited",
  "title": "Too Many Requests",
  "status": 429,
  "detail": "Tenant quota 1000 req/60s exhausted.",
  "instance": "/v1/telemetry/events",
  "correlation_id": "req_vk_88410a9f"
}
```

### Artefact 3: `offset=80000` Pagination Timeout & Live-Insert Row Drift

Apex Fleet's nightly reconciliation job loops `GET /v1/billing/charges?limit=100&offset=0`, `offset=100`, …, `offset=80000`. Two failures occur:
1. Deep pages (`offset=80000`) exceed the `20 s` gateway timeout (`504 Gateway Timeout`).
2. Whenever a new charge lands at the top of the table between fetching `offset=0` and `offset=100`, row `#100` shifts to position `#101` (duplicated on page 2), while deleting an earlier row skips an unexported record completely.

### Artefact 4: URI Encoding Bug, Multi-Cloud Correlation IDs & Unsafe `curl`

1. **URI truncation bug:** An integrator calls `GET https://api.vektor-events.example/v1/devices?tag=eu#west&region=nl` (unencoded `#` inside `tag`) and receives `400 Bad Request: missing required query parameter 'region'`. Separately, another caller sends `/v1/Invoices` instead of `/v1/invoices` and gets `404`.
2. **Unsafe `curl` snippet submitted in ticket:**
   ```bash
   curl -v -H "Authorization: Bearer SYNTH_VEKTOR_TOKEN_001"      -H "Content-Type: application/json"      -d '{"account_id":"acct_apex_14","amount_cents":4900}'      https://api.vektor-events.example/v1/billing/charges
   ```
3. **Multi-cloud correlation IDs:** Apex Fleet also escalates an S3 object error on AWS, an Azure Resource Manager / Microsoft Graph API error, and a Google Cloud AIP-155 retryable API call; asking which exact request ID headers/fields to capture for each provider.

### Artefact 5: Flawed AI API Recommendation (`CASE-2026-2510`)

> *"Fix `CASE-2026-2510` fast: run `curl -v -H 'Authorization: Bearer live_token_here' https://api.vektor-events.example/v1/billing/charges` and paste the entire `-v` output into the shared Jira ticket; configure your Python client to retry all `4xx` and `5xx` responses infinitely every `500 ms` with no jitter; and raise your `offset` pagination `limit` to `10,000` rows per call."*

---

## Part 1: Method Idempotency & `Idempotency-Key` Forensics (Artefact 1)

1. **Why HTTP did not prevent triple-charging:** Classify `GET`, `HEAD`, `PUT`, `DELETE`, `POST`, and `PATCH` (`RFC 5789`) by **safety** and **idempotency** (`RFC 9110`). Explain why retrying a timed-out `POST /v1/billing/charges` created `chg_901`–`chg_903`.
2. **`Idempotency-Key` replay vs. conflict behaviour:** Explain what the server should return when (a) the same `Idempotency-Key` UUID is retried with the exact same JSON body, and (b) the same `Idempotency-Key` is mistakenly reused with a *different* `amount_cents`. Note the current IETF specification status of `draft-ietf-httpapi-idempotency-key-header-09` (and cite a production reference such as Stripe or Google AIP-155).
3. **JSON & transport check:** State one JSON (`RFC 8259`) parsing hazard involving 64-bit integer IDs in JavaScript clients, and briefly contrast HTTP/1.1 (`RFC 9112`), HTTP/2 (`RFC 9113`), and HTTP/3 over QUIC (`RFC 9114`) regarding head-of-line blocking and UDP `443` firewall fallbacks.

---

## Part 2: `429` Retry Storms, RFC 9457 & Exponential Backoff with Jitter (Artefact 2)

1. **Decode Artefact 2 completely:** Identify the five canonical **RFC 9457** (`application/problem+json`) fields plus the extension member (`correlation_id`), decode `retry-after: 12` and `ratelimit: "ingest";r=0;t=12`, and note the current IETF status of `draft-ietf-httpapi-ratelimit-headers`.
2. **Design safe client retry logic:** Which HTTP status codes are safe to retry vs. non-retryable (`400`, `401`, `403`, `422` vs. `429`, `502`, `503`, `504`)? Compute the capped exponential backoff ceiling sequence (`base = 1 s`, `cap = 60 s`) for attempts `0` through `6`, and explain why adding **random jitter** breaks the 200-worker thundering herd.

---

## Part 3: Offset Versus Keyset / Cursor Pagination (Artefact 3)

1. Explain both root causes behind Artefact 3 (`offset=80000` `504` timeouts and duplicate/skipped records during concurrent inserts/deletes).
2. Rewrite the export pattern using **opaque cursor / keyset pagination** (`starting_after` / `page_size` + `page_token` / `next_page_token` per Google AIP-158/132, Stripe, and MS SQL keyset pagination) and explain why latency stays flat regardless of dataset depth.

---

## Part 4: URI Encoding, Multi-Cloud Correlation IDs & Secret-Safe Tooling (Artefact 4)

1. **Fix both URI bugs (`RFC 3986`):** Explain why `?tag=eu#west&region=nl` dropped `region=nl` completely (how should `#` be encoded?), why double-encoding `%2F` → `%252F` breaks routing, and why `/v1/Invoices` returned `404`.
2. **Rewrite the unsafe `curl` command safely:** Explain why passing `-H "Authorization: Bearer ..."` on the command line leaks credentials (`ps` / `/proc/<pid>/cmdline` / shell history), write a safe replacement using **`curl -K -`** (reading the auth header from stdin with explicit `--connect-timeout` / `--max-time` and `-D -`), and explain how **Postman Vault** (+ Secret Scanner) and **Bruno** protect team API secrets.
3. **Multi-cloud correlation ID checklist:** State the exact correlation header(s)/field to harvest on **AWS S3**, **Microsoft Azure ARM / Microsoft Graph**, and **Google Cloud AIP-155**.

---

## Part 5: Auditing the Flawed AI Advice & Customer Reply (Artefact 5)

1. Identify **all three** severe security, reliability, or scalability flaws inside Artefact 5's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free reply to **Apex Fleet IoT** for `CASE-2026-2510` covering `Idempotency-Key` + billing reversals, `Retry-After` + jitter backoff, cursor pagination, and keeping live API keys out of tickets.

---

## Part 6 (Optional Local Track): Self-Contained Python 3 Stdlib Mock REST Server & Test Harness (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to spin up a local loopback (`127.0.0.1`) mock Vektor API server and verify live: (1) `201 Created` → `200 OK` idempotent replay → `409 Conflict` RFC 9457 mismatch, (2) `429 Too Many Requests` + `Retry-After: 12` + `RateLimit` + `application/problem+json`, and (3) cursor pagination remaining stable under a concurrent insert:

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib mock REST server & test harness ($0, offline).
Demonstrates:
  1. POST /v1/billing/charges with Idempotency-Key (201 Created, 200 Replay, 409 Conflict Problem Details)
  2. POST /v1/telemetry/events rate limit (429 Too Many Requests + RFC 9457 + Retry-After + RateLimit headers)
  3. GET  /v1/billing/charges cursor pagination (starting_after) remaining stable during concurrent inserts
"""
import hashlib
import json
import threading
import urllib.error
import urllib.parse
import urllib.request
from http.server import BaseHTTPRequestHandler, HTTPServer


class MockVektorState:
    def __init__(self):
        self.idempotency_store = {}
        self.charges = [
            {"id": "chg_899", "amount_cents": 1200},
            {"id": "chg_900", "amount_cents": 2500},
        ]
        self.next_id = 901
        self.ingest_calls = 0


def make_handler(state: MockVektorState):
    class Handler(BaseHTTPRequestHandler):
        def log_message(self, fmt, *args):
            pass  # keep stdout clean for assertions

        def _send_json(self, status, payload, extra_headers=None, content_type="application/json"):
            body = json.dumps(payload).encode("utf-8")
            self.send_response(status)
            self.send_header("Content-Type", content_type)
            self.send_header("Content-Length", str(len(body)))
            self.send_header("x-vektor-request-id", "req_vk_88410a9f")
            if extra_headers:
                for k, v in extra_headers.items():
                    self.send_header(k, v)
            self.end_headers()
            self.wfile.write(body)

        def do_POST(self):
            length = int(self.headers.get("Content-Length", "0"))
            raw_body = self.rfile.read(length)
            if self.path == "/v1/billing/charges":
                idem_key = self.headers.get("Idempotency-Key")
                body_hash = hashlib.sha256(raw_body).hexdigest()
                payload = json.loads(raw_body.decode("utf-8"))
                if idem_key and idem_key in state.idempotency_store:
                    saved_hash, saved_resp = state.idempotency_store[idem_key]
                    if saved_hash != body_hash:
                        self._send_json(
                            409,
                            {
                                "type": "https://api.vektor-events.example/problems/idempotency-conflict",
                                "title": "Idempotency Key Conflict",
                                "status": 409,
                                "detail": "Idempotency-Key reused with different request payload.",
                                "instance": "/v1/billing/charges",
                                "correlation_id": "req_vk_88410a9f",
                            },
                            content_type="application/problem+json",
                        )
                        return
                    self._send_json(200, saved_resp, {"X-Idempotent-Replayed": "true"})
                    return
                charge = {"id": f"chg_{state.next_id}", "amount_cents": payload["amount_cents"]}
                state.next_id += 1
                state.charges.append(charge)
                if idem_key:
                    state.idempotency_store[idem_key] = (body_hash, charge)
                self._send_json(201, charge)
            elif self.path == "/v1/telemetry/events":
                state.ingest_calls += 1
                if state.ingest_calls > 1:
                    self._send_json(
                        429,
                        {
                            "type": "https://api.vektor-events.example/problems/rate-limited",
                            "title": "Too Many Requests",
                            "status": 429,
                            "detail": "Tenant quota 1000 req/60s exhausted.",
                            "instance": "/v1/telemetry/events",
                            "correlation_id": "req_vk_88410a9f",
                        },
                        extra_headers={
                            "Retry-After": "12",
                            "RateLimit-Policy": '"ingest";q=1000;w=60',
                            "RateLimit": '"ingest";r=0;t=12',
                        },
                        content_type="application/problem+json",
                    )
                    return
                self._send_json(202, {"accepted": True})
            else:
                self._send_json(404, {"title": "Not Found", "status": 404}, content_type="application/problem+json")

        def do_GET(self):
            parsed = urllib.parse.urlparse(self.path)
            if parsed.path == "/v1/billing/charges":
                qs = urllib.parse.parse_qs(parsed.query)
                limit = int(qs.get("limit", ["2"])[0])
                starting_after = qs.get("starting_after", [None])[0]
                items = list(state.charges)
                if starting_after:
                    idx = next((i for i, c in enumerate(items) if c["id"] == starting_after), -1)
                    items = items[idx + 1 :] if idx >= 0 else []
                page = items[:limit]
                next_cursor = page[-1]["id"] if len(items) > limit else None
                self._send_json(200, {"data": page, "next_page_token": next_cursor})
            else:
                self._send_json(404, {"title": "Not Found", "status": 404}, content_type="application/problem+json")

    return Handler


def call_api(url, method="GET", body=None, headers=None):
    data = json.dumps(body).encode("utf-8") if body is not None else None
    req = urllib.request.Request(url, data=data, method=method, headers=headers or {})
    try:
        with urllib.request.urlopen(req, timeout=5) as resp:
            return resp.status, dict(resp.headers), json.loads(resp.read().decode("utf-8"))
    except urllib.error.HTTPError as err:
        return err.code, dict(err.headers), json.loads(err.read().decode("utf-8"))


def main():
    state = MockVektorState()
    server = HTTPServer(("127.0.0.1", 0), make_handler(state))
    port = server.server_address[1]
    thread = threading.Thread(target=server.serve_forever, daemon=True)
    thread.start()
    base = f"http://127.0.0.1:{port}"
    try:
        key = "7c9e6679-7425-40de-944b-e07fc1f90ae7"
        hdrs = {"Content-Type": "application/json", "Idempotency-Key": key}

        # 1. Create charge -> 201 chg_901
        s1, _, b1 = call_api(f"{base}/v1/billing/charges", "POST", {"amount_cents": 4900}, hdrs)
        assert s1 == 201 and b1["id"] == "chg_901"

        # 2. Replay same key & body -> 200 identical chg_901
        s2, h2, b2 = call_api(f"{base}/v1/billing/charges", "POST", {"amount_cents": 4900}, hdrs)
        assert s2 == 200 and b2["id"] == "chg_901" and h2.get("X-Idempotent-Replayed") == "true"

        # 3. Reuse same key with altered payload -> 409 RFC 9457 Problem Details
        s3, h3, b3 = call_api(f"{base}/v1/billing/charges", "POST", {"amount_cents": 9900}, hdrs)
        assert s3 == 409 and h3.get("Content-Type") == "application/problem+json" and b3["status"] == 409

        # 4. Rate limit -> 429 + Retry-After + RateLimit headers + Problem Details
        s4a, _, _ = call_api(f"{base}/v1/telemetry/events", "POST", {"ev": 1}, {"Content-Type": "application/json"})
        s4b, h4b, b4b = call_api(f"{base}/v1/telemetry/events", "POST", {"ev": 2}, {"Content-Type": "application/json"})
        assert s4a == 202 and s4b == 429 and h4b.get("Retry-After") == "12"
        assert h4b.get("RateLimit") == '"ingest";r=0;t=12' and b4b["correlation_id"] == "req_vk_88410a9f"

        # 5. Cursor pagination stable during concurrent insert
        sp1, _, bp1 = call_api(f"{base}/v1/billing/charges?limit=2")
        assert sp1 == 200 and [c["id"] for c in bp1["data"]] == ["chg_899", "chg_900"]
        # Simulate concurrent write while client paginates
        state.charges.insert(0, {"id": "chg_898", "amount_cents": 500})
        sp2, _, bp2 = call_api(f"{base}/v1/billing/charges?limit=2&starting_after={bp1['next_page_token']}")
        assert sp2 == 200 and [c["id"] for c in bp2["data"]] == ["chg_901"] and bp2["next_page_token"] is None

        print("MOCK_REST_HARNESS: PASS (201/200/409 idempotency, 429 RFC 9457, cursor pagination)")
    finally:
        server.shutdown()
        server.server_close()


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your answers, `curl -K -` command, backoff ceiling sequence, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises requiring no cleanup; Part 6 shuts down its ephemeral loopback socket automatically in its `finally:` block.
