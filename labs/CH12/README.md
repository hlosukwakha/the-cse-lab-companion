# Lab 12: Multi-Protocol API Contracts: GraphQL `200 OK` Errors, gRPC HTTP/2 Trailers, SOAP 1.2, and AWS SigV4 Forensics

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 12, §12.8, *Multi-protocol API contracts*, page 158 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 12: API Contracts and Integration Debugging

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 multi-protocol forensics); optional Part 6 self-contained Python 3 stdlib mock REST + GraphQL server harness tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic API contracts, traces, and local loopback Python 3 mock server; no cloud account required)
- **Prerequisites:** Read Chapter 12, especially §12.1–§12.6.
- **Synthetic Data Notice:** All hostnames (`api.vektor-events.example`, RFC 6761), hosts (`dc-ams-01`), account IDs (`acct_nb_01`), ticket IDs (`CASE-2026-2704`), request IDs (`9F8A7B6C5D4E3F2A`), and CLI traces are 100% synthetic. Never paste unredacted `aws --debug`, `az --debug`, or `gcloud --log-http` logs containing live `Authorization` or session tokens into tickets or AI tools.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Separate contract and wire-framing failures across OpenAPI v3.2.1/v3.1.x, API version pins, GraphQL, gRPC/Protocol Buffers over HTTP/2, legacy SOAP 1.2 Part 1, and AWS SigV4 signed APIs.
2. **Collect and verify:** Reduce noisy customer SDK stack traces to minimal raw HTTP reproductions and safely redact `aws --debug`, `az --debug`, and `gcloud --log-http --verbosity=debug` wire traces.
3. **Discriminate and isolate:** Diagnose GraphQL `HTTP 200 OK` partial `errors[]` and N+1/depth limits, gRPC HTTP/1.1 trailer stripping and Protobuf field-number reuse, SOAP 1.2 `env:Sender` / `wsa:ActionMismatch`, and AWS SigV4 `21`-minute clock skew or proxy `SignedHeaders` mutation.
4. **Act, escalate, and communicate:** Draft a calm, accurate customer reply for `CASE-2026-2704` and reject a flawed AI multi-protocol recommendation.

---

## Synthetic Diagnostic Bundle (`CASE-2026-2704`)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: GraphQL `HTTP 200 OK` Partial Failure vs. REST `503` (`api.vektor-events.example`)

At `09:20 UTC`, **Vektor Telemetry & Billing API's** status-only monitor reports `100%` `200 OK` on `POST https://api.vektor-events.example/graphql`, yet **Northbridge Freight Logistics** (`acct_nb_01`) sees blank invoice totals:

```http
HTTP/2 200 OK
content-type: application/json

{
  "data": {
    "account": {
      "id": "acct_nb_01",
      "invoices": null
    }
  },
  "errors": [
    {
      "message": "Downstream billing service unavailable",
      "path": ["account", "invoices"],
      "extensions": {"code": "DOWNSTREAM_UNAVAILABLE"}
    }
  ]
}
```

*(Also note: a second partner query nesting `account -> invoices -> lineItems -> account -> ...` 10 levels deep is rejected before execution, and an unbatched list query of `100` accounts triggers `101` database queries inside one `POST /graphql`.)*

### Artefact 2: gRPC HTTP/1.1 Proxy Downgrade & Protobuf Refactor Hazard

1. **Ingress change breaking `tax-calc.internal:50051`:** After a reverse-proxy ingress route was switched from HTTP/2 (`h2`) to **HTTP/1.1**, every gRPC call returns `StatusCode.UNAVAILABLE` / missing `grpc-status` trailer despite initial `:status: 200`.
2. **HTTP-to-gRPC fallback mapping:** An edge proxy in front of another gRPC service returns plain HTTP `401`, `403`, and `503` responses without gRPC headers; determine which canonical gRPC status codes the client SDK maps them to.
3. **Protobuf schema PR (`tax.proto`):** A developer proposes deleting deprecated `string legacy_region = 3;` and immediately adding `int32 currency_code = 3;` to reuse tag `3`.

### Artefact 3: OpenAPI Versioning, `Deprecation`/`Sunset` Headers & SOAP 1.2 Fault

1. **REST contract headers on `/v1/accounts/acct_nb_01/invoices`:**
   ```http
   HTTP/2 503 Service Unavailable
   Deprecation: @1796083200
   Sunset: Tue, 01 Jun 2027 00:00:00 GMT
   Link: <https://api.vektor-events.example/docs/v2-migration>; rel="sunset"
   ```
   *(Contrast how Google AIP-185, Stripe `Stripe-Version`, and GitHub `X-GitHub-Api-Version` manage breaking changes across OpenAPI v3.2.1 / v3.1.x contracts.)*
2. **Northbridge legacy SOAP 1.2 customs bridge fault:**
   ```xml
   <env:Envelope xmlns:env="http://www.w3.org/2003/05/soap-envelope"
                 xmlns:wsa="http://www.w3.org/2005/08/addressing">
     <env:Body>
       <env:Fault>
         <env:Code>
           <env:Value>env:Sender</env:Value>
           <env:Subcode><env:Value>wsa:ActionMismatch</env:Value></env:Subcode>
         </env:Code>
         <env:Reason><env:Text xml:lang="en">Action header does not match operation.</env:Text></env:Reason>
       </env:Fault>
     </env:Body>
   </env:Envelope>
   ```

### Artefact 4: SDK Traceback Isolation & Redacted `aws --debug` SigV4 Trace (`dc-ams-01`)

Northbridge's `dc-ams-01` archive worker throws a 60-line Python boto3 `ClientError: SignatureDoesNotMatch` traceback on `PutObject`. Running `aws s3api put-object --debug` (redacted before sharing) reveals:

```text
# Host UTC wall clock at time of request: 2026-12-11T09:22:15Z
# Signed request headers sent by dc-ams-01:
X-Amz-Date: 20261211T090112Z
Authorization: AWS4-HMAC-SHA256 Credential=[REDACTED]/20261211/eu-west-1/s3/aws4_request, SignedHeaders=content-type;host;x-amz-content-sha256;x-amz-date, Signature=[REDACTED]
X-Amz-Security-Token: [REDACTED]

# AWS S3 response (09:22:15Z):
HTTP/1.1 403 Forbidden
x-amz-request-id: 9F8A7B6C5D4E3F2A
x-amz-id-2: [SYNTH_EXTENDED_ID]
Code: SignatureDoesNotMatch
```

### Artefact 5: Flawed AI Multi-Protocol Recommendation (`CASE-2026-2704`)

> *"Fix `CASE-2026-2704` fast: downgrade your gRPC proxy backend to HTTP/1.1 so you can read plain text headers easily; reuse deleted Protobuf field tag `3` for `currency_code` to keep payloads compact; rotate your AWS IAM access keys immediately to fix `SignatureDoesNotMatch`; and paste the full unedited output of `aws --debug`, `az --debug`, and `gcloud --log-http` into this ticket."*

---

## Part 1: GraphQL `200 OK` Partial Errors, Depth Limits & N+1 Traps (Artefact 1)

1. Why did Vektor's HTTP-status-only monitor show `100%` uptime while `acct_nb_01` saw blank invoices? Note the current specification status of GraphQL over HTTP (`GAP-CH12-02`).
2. Explain the two secondary GraphQL traps in Artefact 1: **query depth/complexity limits** and **N+1 resolver latency** (`100` accounts → `101` DB queries).

---

## Part 2: gRPC HTTP/2 Trailers, Status Mapping & Protobuf Tags (Artefact 2)

1. **Why HTTP/1.1 broke gRPC:** Explain how gRPC over HTTP/2 (`RFC 9113`, ALPN `h2`) transmits `grpc-status` and `grpc-message` inside **HTTP/2 trailing headers**, and why switching the ingress to HTTP/1.1 broke `tax-calc.internal:50051`.
2. **HTTP-to-gRPC status mapping:** Map plain HTTP `401`, `403`, and `429`/`502`/`503`/`504` to their canonical gRPC status codes.
3. **Reject Protobuf tag reuse:** Why does reusing deleted field number `3` (`string` → `int32`) corrupt wire payloads silently, and what exact Protobuf keyword protects retired field numbers?

---

## Part 3: OpenAPI Versioning, `Deprecation`/`Sunset` & SOAP 1.2 Part 1 (Artefact 3)

1. Decode `Deprecation: @1796083200` (`RFC 9745`) and `Sunset: Tue, 01 Jun 2027 00:00:00 GMT` (`RFC 8594`), and contrast API versioning across **Google AIP-185**, **Stripe** (`Stripe-Version`), and **GitHub** (`X-GitHub-Api-Version`) alongside OpenAPI v3.2.1/v3.1.x compatibility rules.
2. From the SOAP 1.2 Part 1 `<env:Fault>`, explain what `env:Sender` (vs. `env:Receiver`) and `wsa:ActionMismatch` prove about which side owns the fix.

---

## Part 4: SDK Isolation, AWS SigV4 Clock Skew & Safe Cloud CLI Debugging (Artefact 4)

1. **SDK-to-raw-HTTP isolation:** How do you determine whether a 60-line SDK traceback is a client SDK bug vs. an API server bug?
2. **AWS SigV4 root cause & math:** Calculate the exact clock skew between `dc-ams-01`'s `X-Amz-Date` (`09:01:12Z`) and UTC (`09:22:15Z`), compare it against AWS SigV4's verified **`15`-minute** window, explain why rotating IAM keys will *not* fix this, and name the second common infrastructure cause of `SignatureDoesNotMatch` (proxy mutation of `SignedHeaders` / URI re-encoding).
3. **Cloud CLI debug flags & redaction:** Name the wire-level debug flag and primary request correlation ID header(s) for **AWS CLI**, **Azure CLI**, and **Google Cloud CLI (`gcloud`)**, and state what secrets must be scrubbed before sharing output.

---

## Part 5: Auditing the Flawed AI Suggestion & Customer Reply (Artefact 5)

1. Identify **all four** technical or security errors inside Artefact 5's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free reply for `CASE-2026-2704` addressing GraphQL/gRPC HTTP/2 restoration, `dc-ams-01` NTP clock sync (no key rotation needed), and SOAP 1.2 `wsa:ActionMismatch`.

---

## Part 6 (Optional Local Track): Self-Contained Python 3 Stdlib Mock REST + GraphQL Harness (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below to compare live how REST returns `HTTP 503` + `Deprecation`/`Sunset` headers while GraphQL returns **`HTTP 200 OK`** with `data.account.invoices: null` + `errors[]` (and enforces a query depth limit):

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib mock REST + GraphQL server & test harness ($0, offline).
Demonstrates:
  1. GET  /v1/accounts/acct_nb_01/invoices -> HTTP 503 Service Unavailable + Deprecation (RFC 9745) & Sunset (RFC 8594) headers
  2. POST /graphql -> HTTP 200 OK with partial data + non-empty errors[] array (hiding downstream failure from status-only monitors!)
  3. POST /graphql depth limit rejection (HTTP 200 / 400 with depth-limit error)
"""
import json
import threading
import urllib.error
import urllib.request
from http.server import BaseHTTPRequestHandler, HTTPServer


class MockApiHandler(BaseHTTPRequestHandler):
    def log_message(self, fmt, *args):
        pass

    def _send_json(self, status, payload, extra_headers=None):
        body = json.dumps(payload).encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        if extra_headers:
            for k, v in extra_headers.items():
                self.send_header(k, v)
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        if self.path == "/v1/accounts/acct_nb_01/invoices":
            self._send_json(
                503,
                {
                    "error": "DOWNSTREAM_UNAVAILABLE",
                    "detail": "Internal gRPC tax-calc service unavailable (HTTP/1.1 trailer strip).",
                    "correlation_id": "9F8A7B6C5D4E3F2A",
                },
                extra_headers={
                    "Deprecation": "@1796083200",
                    "Sunset": "Tue, 01 Jun 2027 00:00:00 GMT",
                    "Link": '<https://api.vektor-events.example/docs/v2-migration>; rel="sunset"',
                },
            )
        else:
            self._send_json(404, {"error": "not_found"})

    def do_POST(self):
        length = int(self.headers.get("Content-Length", "0"))
        body = json.loads(self.rfile.read(length).decode("utf-8"))
        if self.path == "/graphql":
            query = body.get("query", "")
            if query.count("{") > 6:
                self._send_json(
                    200,
                    {
                        "data": None,
                        "errors": [
                            {
                                "message": "Query exceeds maximum allowed depth of 6",
                                "extensions": {"code": "QUERY_DEPTH_EXCEEDED"},
                            }
                        ],
                    },
                )
                return
            self._send_json(
                200,
                {
                    "data": {"account": {"id": "acct_nb_01", "invoices": None}},
                    "errors": [
                        {
                            "message": "Downstream billing service unavailable",
                            "path": ["account", "invoices"],
                            "extensions": {"code": "DOWNSTREAM_UNAVAILABLE"},
                        }
                    ],
                },
            )
        else:
            self._send_json(404, {"error": "not_found"})


def call_api(url, method="GET", body=None, headers=None):
    data = json.dumps(body).encode("utf-8") if body is not None else None
    req = urllib.request.Request(url, data=data, method=method, headers=headers or {})
    try:
        with urllib.request.urlopen(req, timeout=5) as resp:
            return resp.status, dict(resp.headers), json.loads(resp.read().decode("utf-8"))
    except urllib.error.HTTPError as err:
        return err.code, dict(err.headers), json.loads(err.read().decode("utf-8"))


def main():
    server = HTTPServer(("127.0.0.1", 0), MockApiHandler)
    port = server.server_address[1]
    thread = threading.Thread(target=server.serve_forever, daemon=True)
    thread.start()
    base = f"http://127.0.0.1:{port}"
    try:
        # 1. REST endpoint returns explicit HTTP 503 + RFC 9745 Deprecation & RFC 8594 Sunset headers
        s1, h1, b1 = call_api(f"{base}/v1/accounts/acct_nb_01/invoices")
        assert s1 == 503 and b1["error"] == "DOWNSTREAM_UNAVAILABLE"
        assert h1.get("Deprecation") == "@1796083200"
        assert "2027" in h1.get("Sunset", "")

        # 2. GraphQL returns HTTP 200 OK with partial data (invoices=null) + non-empty errors[]
        gql_query = {"query": "{ account(id: \"acct_nb_01\") { id invoices { total } } }"}
        s2, _, b2 = call_api(f"{base}/graphql", "POST", gql_query, {"Content-Type": "application/json"})
        assert s2 == 200 and b2["data"]["account"]["invoices"] is None
        assert len(b2["errors"]) == 1 and b2["errors"][0]["extensions"]["code"] == "DOWNSTREAM_UNAVAILABLE"

        # 3. Deeply nested GraphQL query triggers depth-limit protection
        deep_q = {"query": "{ a { b { c { d { e { f { g } } } } } } }"}
        s3, _, b3 = call_api(f"{base}/graphql", "POST", deep_q, {"Content-Type": "application/json"})
        assert s3 == 200 and b3["errors"][0]["extensions"]["code"] == "QUERY_DEPTH_EXCEEDED"

        print("MOCK_REST_GQL_HARNESS: PASS (REST 503+Deprecation/Sunset, GraphQL 200 partial errors[], depth limit)")
    finally:
        server.shutdown()
        server.server_close()


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your answers, clock-skew math, CLI debug flags, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises requiring no cleanup; Part 6 shuts down its ephemeral loopback socket automatically on exit.
