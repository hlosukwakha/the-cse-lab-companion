# Lab 13: Event-Driven Forensics: Webhook HMACs, Duplicate Retries, Poison-Pill DLQs, and Kafka Partition Lag

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 13, §13.8, *Webhook and queue forensics*, page 172 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 13: Webhooks, Queues, Pub/Sub, and Asynchronous Event-Driven Integrations

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 asynchronous forensics); optional Part 6 self-contained Python 3 stdlib webhook HMAC + replay + deduplication + DLQ redrive harness tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic webhook/queue/Kafka captures plus self-contained local loopback Python 3 harness; no cloud account required)
- **Prerequisites:** Read Chapter 13, especially §13.1–§13.6.
- **Synthetic Data Notice:** All endpoints (`hooks.vektor-events.example`, `receiver.client-app.example`, RFC 6761), customers (**Nordic Fleet Labs**, `tnt_nordic_99`), ticket IDs (`CASE-2026-2918`), webhook IDs (`msg_vk_4011`), W3C traceparent IDs (`00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01`), queue names (`billing-events-dlq`), and signing secrets (`synth_secret_old_001` / `synth_secret_new_002`) are 100% synthetic.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Locate asynchronous integration faults across webhook senders/receivers, queue visibility/lock timeouts, pub/sub ack deadlines, Kafka partition offsets, and Dead-Letter Queues without false cross-cloud equivalence.
2. **Collect and verify:** Trace single events across decoupled systems using CloudEvents v1.0 (`id`, `source`, `type`), W3C Trace Context (`traceparent`/`tracestate`), delivery logs, and sampled DLQ envelopes without host shell access.
3. **Discriminate and isolate:** Diagnose JSON re-serialisation breaking raw-body HMAC signatures, slow synchronous webhook handlers triggering duplicate retries, poison-pill schema errors (`schema_version: "2.1"`) piling into `billing-events-dlq`, and Kafka single-partition key hotspots.
4. **Act, escalate, and communicate:** Prescribe raw-body constant-time HMAC checks, dual-secret rotation, fast `202` + `event_id` deduplication, safe 4-step DLQ redrive, and Transactional Outbox fixes while rejecting hazardous AI webhook/DLQ shortcuts.

---

## Synthetic Diagnostic Bundle (`CASE-2026-2918`, Vektor Telemetry & Billing API)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: 100% Webhook `401 Invalid Signature` After Receiver Refactor (`Nordic Fleet Labs`)

At `15:05 UTC`, **Nordic Fleet Labs** refactored their Node.js Express webhook receiver at `https://receiver.client-app.example/webhooks/vektor`. Immediately, 100% of deliveries from `hooks.vektor-events.example` fail with `401` in `12 ms` even though the shared signing secret never changed:

```text
# Vektor outbound delivery log (15:05:12Z):
POST https://receiver.client-app.example/webhooks/vektor
webhook-id: msg_vk_4011
webhook-timestamp: 1765465512
webhook-signature: v1,8f92a3...
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
Response: HTTP/2 401 Unauthorized (12 ms)

# Customer Express middleware snippet (refactored at 15:04Z):
app.use(express.json());
app.post('/webhooks/vektor', (req, res) => {
  const sig = computeHmac(SECRET, req.headers['webhook-id'], req.headers['webhook-timestamp'], JSON.stringify(req.body));
  if (sig == req.headers['webhook-signature']) { return res.status(200).send('ok'); }
  return res.status(401).send('Invalid Signature');
});
```

### Artefact 2: Duplicate `invoice.paid` Customer Emails on Slow Synchronous Receiver

On a second Nordic Fleet billing receiver (`POST /webhooks/billing`), signature verification passes, yet customers receive duplicate invoice emails every `35` seconds:

```text
# Vektor outbound delivery log:
Attempt 1 (15:10:00Z): POST /webhooks/billing [id=evt_inv_7721] -> 504 Gateway Timeout (10.0 s)
Attempt 2 (15:10:35Z): POST /webhooks/billing [id=evt_inv_7721] -> 504 Gateway Timeout (10.0 s)
Attempt 3 (15:11:10Z): POST /webhooks/billing [id=evt_inv_7721] -> 200 OK (6.8 s)

# Customer receiver behaviour:
- Synchronously renders a PDF invoice (9 s) + calls external SMTP (5 s) = 14 s BEFORE returning HTTP 200!
- Zero event_id deduplication table in PostgreSQL.
```

### Artefact 3: `billing-events-dlq` Poison Pills & Kafka `4.4` Partition `2` Hotspot

1. **AWS SQS `billing-events-dlq`:** `4,200` messages landed in `billing-events-dlq` after `maxReceiveCount = 5`. Sampling 5 messages shows identical structure:
   ```json
   {"specversion":"1.0","id":"evt_99401","source":"https://api.vektor-events.example/billing","type":"com.vektor.invoice.settled","schema_version":"2.1","data":{"amount_minor":"7500"}}
   ```
   Consumer error log: `ValueError: expected int for amount_minor, got str`.
2. **Apache Kafka `4.4` `billing-events` topic (4 partitions, 4 consumers in consumer group `billing-cg`):**
   ```text
   Partition  Current_Offset  Log_End_Offset  Consumer_Lag  Dominant_Key
   0          120400          120400          0             (mixed tenants)
   1          119880          119880          0             (mixed tenants)
   2          140210          220210          80000         tnt_nordic_99
   3          121015          121015          0             (mixed tenants)
   ```

### Artefact 4: Multi-Cloud Broker Controls & Dual-Write Consistency Drift

1. A separate Vektor service writes an order to PostgreSQL and then calls `sqs.send_message()` as a second step; during a brief network drop, `19` orders committed to PostgreSQL with zero corresponding events published.
2. Compare how **AWS SQS/SNS/EventBridge**, **Microsoft Azure Service Bus/Event Grid**, and **Google Cloud Pub/Sub** handle ordering, retry/DLQ controls, and visibility/lock/ack deadlines.

### Artefact 5: Flawed AI Asynchronous Recommendation (`CASE-2026-2918`)

> *"Fix `CASE-2026-2918` right away: disable HMAC signature verification on `receiver.client-app.example` (or keep `JSON.stringify(req.body)` with `if (sig == expected)`), run PDF rendering and SMTP synchronously before sending `200 OK` so you are sure the email went out, and click 'Redrive All' on `billing-events-dlq` at maximum speed to drain the `4,200` messages immediately."*

---

## Part 1: Webhook HMAC Security & Zero-Downtime Rotation (Artefact 1)

1. **Identify all three security/functional bugs** inside Nordic Fleet's refactored Express snippet (`JSON.stringify(req.body)`, `==`, and missing timestamp replay check) and write the exact fix pattern (raw body bytes, constant-time compare, replay tolerance).
2. **Zero-downtime secret rotation:** Under the **Standard Webhooks Specification**, how should a receiver verify incoming signatures during a signing-secret rotation so zero valid webhooks are rejected?

---

## Part 2: Slow Synchronous Receivers, Delivery Semantics & Deduplication (Artefact 2)

1. Explain why a `14`-second synchronous PDF+SMTP handler against a `10`-second webhook sender timeout produced duplicate customer emails under **at-least-once** delivery.
2. Contrast **at-most-once**, **at-least-once**, and **effectively-once** delivery, and specify the two-part fix (fast `202 Accepted` + async worker queue + `event_id` deduplication store).

---

## Part 3: Poison-Pill DLQ Recovery & Kafka Partition Skew (Artefact 3)

1. **Safe 4-step DLQ redrive protocol:** Why would clicking "Redrive All" on `billing-events-dlq` right now make the incident worse? List the exact 4 steps required to recover all `4,200` `schema_version: "2.1"` messages safely.
2. **Kafka `4.4` partition lag diagnosis:** What do `0` lag on partitions `0`, `1`, and `3` prove as negative evidence? Explain why adding a 5th consumer to `billing-cg` will **not** speed up `partition 2`, why Kafka ordering holds strictly within a single partition, and how to fix the `tnt_nordic_99` hotspot.

---

## Part 4: Multi-Cloud Messaging, Correlation & Transactional Outbox (Artefact 4)

1. **Eliminating dual-write drift:** Explain how the **Transactional Outbox** pattern (and **Saga choreography** with compensating events across microservices) prevents those `19` PostgreSQL orders from missing broker events.
2. **Event correlation standards:** Identify the canonical **CNCF CloudEvents v1.0** attributes visible in Artefact 3 and the **W3C Trace Context** header visible in Artefact 1.
3. **Multi-cloud broker check (Dec 2026):** State the key operational nuance for each platform:
   - **AWS SQS** (Standard vs. FIFO `MessageGroupId`/`MessageDeduplicationId`, `1024 KiB` limit, visibility timeout vs. processing time) & **SNS / EventBridge** (`300s`/`5` vs. Classic `24h`/`185` retries)
   - **Microsoft Azure Service Bus** (Peek-Lock, FIFO sessions, DLQ reason metadata) & **Event Grid**
   - **Google Cloud Pub/Sub** (ack deadline, ordering keys, exactly-once pull, and the IAM requirement on dead-letter topics)

---

## Part 5: Auditing the Flawed AI Advice & Customer Reply (Artefact 5)

1. Identify **all three** severe security, reliability, or operational flaws in Artefact 5's AI suggestion.
2. Draft a concise (4–5 sentence) blame-free reply to **Nordic Fleet Labs** for `CASE-2026-2918` covering raw-body HMAC verification (never disabling HMAC), fast `202` + `event_id` deduplication, and verifying a test event before replay.

---

## Part 6 (Optional Local Track): Self-Contained Python 3 Stdlib Webhook HMAC & DLQ Redrive Harness (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below to reproduce live on `127.0.0.1`: (1) JSON re-serialisation breaking HMAC (`401`), (2) raw-body constant-time verification + dual-secret rotation (`202`), (3) duplicate `msg_vk_4011` deduplication (`emails_sent` stays `1`), (4) stale replay-timestamp rejection (`401`), and (5) `schema_version: "2.1"` poison-pill DLQ capture + safe patched redrive:

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib webhook HMAC, replay, deduplication & DLQ redrive harness ($0, offline).
Demonstrates:
  1. Standard Webhooks / raw-body HMAC-SHA256 verification with hmac.compare_digest (proving JSON re-serialisation fails!)
  2. Dual-secret zero-downtime rotation & replay-window timestamp rejection
  3. Fast 202 Accepted + event_id deduplication preventing duplicate processing on retries
  4. Poison-pill schema_version="2.1" landing in billing-events-dlq after maxReceiveCount=5, then succeeding cleanly on gated redrive after patching the parser
"""
import base64
import hashlib
import hmac
import json
import threading
import time
import urllib.error
import urllib.request
from http.server import BaseHTTPRequestHandler, HTTPServer


def sign_payload(secret: bytes, msg_id: str, timestamp: int, raw_body: bytes) -> str:
    signed_content = f"{msg_id}.{timestamp}.".encode("utf-8") + raw_body
    digest = hmac.new(secret, signed_content, hashlib.sha256).digest()
    return "v1," + base64.b64encode(digest).decode("ascii")


def verify_signature(secrets, msg_id: str, timestamp: int, raw_body: bytes, sig_header: str, now_ts: int, max_age_sec: int = 300):
    if abs(now_ts - timestamp) > max_age_sec:
        return False, "timestamp_out_of_tolerance"
    for secret in secrets:
        expected = sign_payload(secret, msg_id, timestamp, raw_body)
        if hmac.compare_digest(expected, sig_header):
            return True, "ok"
    return False, "signature_mismatch"


class ReceiverState:
    def __init__(self):
        self.active_secrets = [b"synth_secret_old_001", b"synth_secret_new_002"]
        self.processed_event_ids = set()
        self.emails_sent = 0
        self.raw_mode = True  # Toggle to False to reproduce JSON re-serialisation bug!


def make_handler(state: ReceiverState):
    class WebhookHandler(BaseHTTPRequestHandler):
        def log_message(self, fmt, *args):
            pass

        def _send_json(self, status, payload):
            body = json.dumps(payload).encode("utf-8")
            self.send_response(status)
            self.send_header("Content-Type", "application/json")
            self.send_header("Content-Length", str(len(body)))
            self.end_headers()
            self.wfile.write(body)

        def do_POST(self):
            length = int(self.headers.get("Content-Length", "0"))
            raw_body = self.rfile.read(length)
            msg_id = self.headers.get("webhook-id", "")
            ts = int(self.headers.get("webhook-timestamp", "0"))
            sig = self.headers.get("webhook-signature", "")

            # Simulate broken JSON re-serialisation middleware when raw_mode=False
            verify_bytes = raw_body if state.raw_mode else json.dumps(json.loads(raw_body.decode("utf-8")), sort_keys=True).encode("utf-8")
            ok, reason = verify_signature(state.active_secrets, msg_id, ts, verify_bytes, sig, int(time.time()))
            if not ok:
                self._send_json(401, {"error": reason})
                return

            event = json.loads(raw_body.decode("utf-8"))
            event_id = event["id"]
            if event_id in state.processed_event_ids:
                self._send_json(202, {"status": "duplicate_ignored", "event_id": event_id})
                return

            state.processed_event_ids.add(event_id)
            state.emails_sent += 1
            self._send_json(202, {"status": "queued", "event_id": event_id})

    return WebhookHandler


def post_webhook(url, raw_body: bytes, headers: dict):
    req = urllib.request.Request(url, data=raw_body, method="POST", headers=headers)
    try:
        with urllib.request.urlopen(req, timeout=5) as resp:
            return resp.status, json.loads(resp.read().decode("utf-8"))
    except urllib.error.HTTPError as err:
        return err.code, json.loads(err.read().decode("utf-8"))


def simulate_sqs_dlq_and_redrive():
    main_queue = [
        {"id": "evt_101", "schema_version": "2.0", "amount_minor": 4900},
        {"id": "evt_102", "schema_version": "2.1", "amount_minor": "7500"},  # Poison pill for v2.0 parser!
    ]
    dlq = []
    processed = {}
    max_receive_count = 5

    def process_message(msg, parser_patched=False):
        if msg["id"] in processed:
            return True  # Idempotent skip
        amt = msg["amount_minor"]
        if not parser_patched and not isinstance(amt, int):
            raise ValueError(f"Expected int amount_minor, got {type(amt).__name__}")
        processed[msg["id"]] = int(amt)
        return True

    # Phase 1: Unpatched consumer sends poison pill evt_102 to billing-events-dlq after 5 failed receives
    for msg in main_queue:
        for attempt in range(1, max_receive_count + 1):
            try:
                process_message(msg, parser_patched=False)
                break
            except ValueError:
                if attempt == max_receive_count:
                    dlq.append(msg)

    assert len(dlq) == 1 and dlq[0]["id"] == "evt_102" and list(processed.keys()) == ["evt_101"]

    # Phase 2: Deploy patched parser, then safely redrive DLQ
    redriven = list(dlq)
    dlq.clear()
    for msg in redriven:
        process_message(msg, parser_patched=True)
    # Re-verify idempotency if redriven twice
    process_message(redriven[0], parser_patched=True)
    assert len(dlq) == 0 and processed == {"evt_101": 4900, "evt_102": 7500}


def main():
    state = ReceiverState()
    server = HTTPServer(("127.0.0.1", 0), make_handler(state))
    port = server.server_address[1]
    thread = threading.Thread(target=server.serve_forever, daemon=True)
    thread.start()
    url = f"http://127.0.0.1:{port}/webhooks/vektor"
    try:
        # Deliberately non-sorted keys + spaces to mirror real wire JSON formatting
        raw_payload = b'{ "type": "invoice.paid", "id": "msg_vk_4011", "amount": 4900 }'
        now_ts = int(time.time())
        sig_new = sign_payload(b"synth_secret_new_002", "msg_vk_4011", now_ts, raw_payload)
        headers = {
            "Content-Type": "application/json",
            "webhook-id": "msg_vk_4011",
            "webhook-timestamp": str(now_ts),
            "webhook-signature": sig_new,
            "traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
        }

        # 1. Broken JSON re-serialisation middleware -> 401 signature_mismatch
        state.raw_mode = False
        s_bad, b_bad = post_webhook(url, raw_payload, headers)
        assert s_bad == 401 and b_bad["error"] == "signature_mismatch"

        # 2. Raw-body verification + dual-secret rotation -> 202 queued
        state.raw_mode = True
        s_ok, b_ok = post_webhook(url, raw_payload, headers)
        assert s_ok == 202 and b_ok["status"] == "queued" and state.emails_sent == 1

        # 3. Duplicate retry of msg_vk_4011 -> 202 duplicate_ignored (emails_sent stays 1!)
        s_dup, b_dup = post_webhook(url, raw_payload, headers)
        assert s_dup == 202 and b_dup["status"] == "duplicate_ignored" and state.emails_sent == 1

        # 4. Stale replay timestamp (10 minutes old) -> 401 timestamp_out_of_tolerance
        old_ts = now_ts - 600
        old_headers = dict(headers, **{"webhook-timestamp": str(old_ts), "webhook-signature": sign_payload(b"synth_secret_old_001", "msg_vk_4011", old_ts, raw_payload)})
        s_old, b_old = post_webhook(url, raw_payload, old_headers)
        assert s_old == 401 and b_old["error"] == "timestamp_out_of_tolerance"

        # 5. SQS poison-pill -> billing-events-dlq -> patched gated redrive
        simulate_sqs_dlq_and_redrive()

        print("WEBHOOK_DLQ_HARNESS: PASS (raw-body HMAC, dual-secret, replay block, dedup, DLQ redrive)")
    finally:
        server.shutdown()
        server.server_close()


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your answers, 4-step DLQ plan, multi-cloud broker notes, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises requiring no cleanup; Part 6 shuts down its ephemeral loopback socket automatically on exit.
