# Lab 13 Answer Key & Rubric: Webhook Security, Async Delivery Semantics, DLQ Redrive, and Cloud Brokers

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 13, §13.8, *Webhook and queue forensics*, page 172.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Sign exact raw request bytes, compare MACs in constant time, verify a signed timestamp within a bounded tolerance, and allow current/previous secrets only for an approved rotation window.
2. 14 s exceeds 10 s; sender can retry while original handler still completes. Persist event durably before acknowledging, process asynchronously, deduplicate by event ID with atomic side-effect protection.
3. Inspect schema 2.1 failures, patch/validate in a disposable environment, sample and redrive in bounded batches with idempotency, DLQ depth, error rate and pause/rollback criteria.
4. Inspect lag and throughput by partition and key distribution; one hot partition suggests skew while broad lag suggests insufficient throughput or consumers. Confirm before repartitioning.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 13: Webhooks, Queues, Pub/Sub, and Asynchronous Event-Driven Integrations

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; optional Part 6 Python 3 webhook/DLQ harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Webhook HMAC Security & Rotation (Artefact 1)

### 1. Three Bugs Fixed in Nordic Fleet's Receiver

1. **JSON re-serialisation breaks HMAC:** Computing HMAC over `JSON.stringify(req.body)` alters whitespace/key order compared with the wire bytes signed by `hooks.vektor-events.example`; capture and verify against the **untouched raw request body bytes** (e.g., `express.raw({type: 'application/json'})` before JSON parsing) [[249](../../REFERENCES.md#reference-249), [250](../../REFERENCES.md#reference-250), [251](../../REFERENCES.md#reference-251)].
2. **Timing side channel (`==`):** Ordinary string equality leaks byte-by-byte match timing; use **constant-time comparison** (`crypto.timingSafeEqual` in Node.js or `hmac.compare_digest` in Python) [[251](../../REFERENCES.md#reference-251), [249](../../REFERENCES.md#reference-249)].
3. **Missing replay-window check:** Validate `webhook-timestamp` against a bounded tolerance window around current UTC time to reject replayed requests [[249](../../REFERENCES.md#reference-249), [250](../../REFERENCES.md#reference-250)]. Never disable HMAC verification as a workaround.

### 2. Zero-Downtime Secret Rotation

Per the **Standard Webhooks Specification**, support **multiple active signing secrets** simultaneously on the receiver during the rotation window (accepting a webhook if its signature matches either the previous or newly issued secret), then retire the old secret once traffic fully cuts over [[249](../../REFERENCES.md#reference-249)].

---

## Part 2: Worked Solutions: Slow Receivers, Delivery Semantics & Deduplication (Artefact 2)

1. **Why `14 s` synchronous work caused duplicates:** Because `14 s` (PDF + SMTP) exceeded the sender's `10 s` timeout, attempts 1 and 2 timed out (`504`) while the receiver still finished sending the email in the background; causing the sender's **at-least-once** retry loop to deliver `evt_inv_7721` repeatedly [[250](../../REFERENCES.md#reference-250), [251](../../REFERENCES.md#reference-251)].
2. **Delivery semantics & two-part fix:**
   - **At-most-once:** Zero retries (possible silent loss). **At-least-once:** Retries until `ACK` (no silent loss, possible duplicates/reordering). **Effectively-once:** At-least-once delivery paired with **idempotent consumers** [[254](../../REFERENCES.md#reference-254), [255](../../REFERENCES.md#reference-255)].
   - **Fix:** (1) Verify HMAC, enqueue the raw event onto an internal async queue, and return **`200`/`202` immediately**; (2) persist processed `event_id` values (`evt_inv_7721`) in a deduplication table / unique DB constraint so retries are safely ignored [[250](../../REFERENCES.md#reference-250), [251](../../REFERENCES.md#reference-251)].

---

## Part 3: Worked Solutions: Poison-Pill DLQ Recovery & Kafka Lag (Artefact 3)

### 1. Safe 4-Step DLQ Redrive Protocol (`billing-events-dlq`)

Blindly redriving `4,200` `schema_version: "2.1"` messages before fixing the `ValueError` parser simply crashes consumers `5` more times (`maxReceiveCount = 5`) and dumps every message back into `billing-events-dlq` [[255](../../REFERENCES.md#reference-255)]. Follow the 4-step protocol:
1. **Inspect & classify:** Sample DLQ envelopes and error logs (confirmed: `amount_minor` changed from `int` to `str` in `schema_version: "2.1"`).
2. **Deploy & test fix:** Patch the consumer parser to handle string/integer `amount_minor` cleanly and verify on one staging test event.
3. **Verify idempotency:** Confirm partial side effects will not double-bill when events replay.
4. **Rate-controlled redrive:** Use managed **SQS DLQ Redrive** at a bounded throughput while monitoring error rates and DLQ count [[255](../../REFERENCES.md#reference-255)].

### 2. Kafka `4.4` Partition `2` Lag Diagnosis

- **Negative evidence:** `0` lag on partitions `0`, `1`, and `3` falsifies a Kafka broker outage or dead consumer group.
- **Why a 5th consumer will not help:** In **Apache Kafka `4.4`**, each partition is assigned to **at most one consumer** inside a consumer group (`4` partitions = max `4` active consumers in `billing-cg`; a 5th sits idle!), and strict message ordering holds **only within a single partition** [[254](../../REFERENCES.md#reference-254)].
- **Fix:** All `tnt_nordic_99` events hashed to `partition 2` because the partition key was too coarse (`tenant_id`); use a finer-grained entity key (e.g., `tenant_id:invoice_id` or `tenant_id:device_id` where per-entity ordering suffices) and monitor consumer heartbeats to avoid excessive **consumer-group rebalancing** [[254](../../REFERENCES.md#reference-254)].

---

## Part 4: Worked Solutions: Multi-Cloud Brokers, Correlation & Transactional Outbox (Artefact 4)

1. **Transactional Outbox & Sagas:** Writing the PostgreSQL order and inserting an `outbox` row inside the **same local ACID transaction**; then publishing committed rows asynchronously via a relay/CDC process; eliminates dual-write drift completely [[261](../../REFERENCES.md#reference-261)]. Across multiple services without a shared DB, **Saga choreography** coordinates local outbox transactions with compensating events on downstream failure [[261](../../REFERENCES.md#reference-261)].
2. **Correlation standards:** Artefact 3 uses **CNCF CloudEvents v1.0** (`specversion`, `id`, `source`, `type`) [[252](../../REFERENCES.md#reference-252)]; Artefact 1 propagates **W3C Trace Context** (`traceparent`, plus optional `tracestate`) for end-to-end distributed correlation [[253](../../REFERENCES.md#reference-253)].
3. **Multi-cloud broker nuances (book reference baseline: December 2026):**
   - **AWS SQS / SNS / EventBridge:** SQS supports up to **`1024 KiB`** messages, separates Standard (at-least-once) from FIFO (`MessageGroupId` ordering + `MessageDeduplicationId`), and requires visibility timeout > p99 processing time to prevent concurrent duplicate processing [[255](../../REFERENCES.md#reference-255)]; SNS provides fan-out subscription retry policies & DLQs [[258](../../REFERENCES.md#reference-258)]; EventBridge API Destinations distinguish shorter scoped retry profiles (e.g., `300s`/`5` attempts) from Classic (`24h`/`185`) with DLQ capture [[259](../../REFERENCES.md#reference-259)].
   - **Microsoft Azure Service Bus & Event Grid:** Service Bus provides Peek-Lock, FIFO Sessions, and built-in DLQ sub-queues carrying explicit dead-letter reason metadata (`MaxDeliveryCountExceeded`) [[257](../../REFERENCES.md#reference-257)]; Event Grid routes push events with retry policies and Blob dead-lettering [[260](../../REFERENCES.md#reference-260)].
   - **Google Cloud Pub/Sub:** Supports ack deadlines, per-key ordering keys, optional exactly-once pull delivery, and dead-letter topics; noting that dead-letter forwarding silently fails unless the Pub/Sub service agent holds explicit publisher/subscriber IAM roles [[256](../../REFERENCES.md#reference-256)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Three Flaws Caught in Artefact 5

1. **Destroys webhook authentication:** Disabling HMAC verification allows arbitrary spoofed events; `JSON.stringify(req.body)` breaks raw-body signatures; `==` leaks timing side channels [[249](../../REFERENCES.md#reference-249), [250](../../REFERENCES.md#reference-250), [251](../../REFERENCES.md#reference-251)].
2. **Causes duplicate retry storms:** Running `14 s` synchronous PDF/SMTP work before returning `200 OK` breaches webhook timeouts and triggers duplicate deliveries [[250](../../REFERENCES.md#reference-250), [251](../../REFERENCES.md#reference-251)].
3. **Triggers a DLQ poison-pill loop:** Redriving `4,200` unfixed `schema_version: "2.1"` poison pills at full speed crashes consumers again and sends all `4,200` messages straight back into `billing-events-dlq` [[255](../../REFERENCES.md#reference-255)].

### 2. Model Customer Reply (`CASE-2026-2918`)

> *"Hi Nordic Fleet team: we traced both webhook issues in `CASE-2026-2918` using delivery ID `msg_vk_4011` and W3C `traceparent`. First, please keep HMAC verification enabled: the `401` errors began when `express.json()` started re-serialising `req.body` before signature verification; computing the HMAC over untouched raw request bytes (with constant-time comparison and timestamp replay validation) will restore `200 OK` signatures immediately. Second, the duplicate `invoice.paid` emails occurred because synchronous PDF/SMTP work (`14 s`) exceeded our `10 s` delivery timeout and triggered retries; returning `202 Accepted` immediately after enqueuing the event; paired with an `event_id` deduplication table; will make retries completely safe. Once your receiver updates are deployed, let us verify a single test event together before replaying any failed deliveries."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately distinguishes webhooks, queues, pub/sub, event buses, and Kafka partitioned logs across AWS, Azure, GCP, and Kafka without false equivalence. | Assumes Kafka guarantees global ordering across partitions or adds a 5th consumer to a 4-partition topic expecting speedup. |
| **2. Collect & Verify** | Uses CloudEvents `id`, W3C `traceparent`, webhook latency (`12 ms` `401` vs. `10 s` `504`), DLQ sampling, and Kafka per-partition lag cleanly; runs Part 6 harness PASS. | Blames the webhook sender's secret without checking raw-body middleware or ignores `0` lag on healthy Kafka partitions. |
| **3. Discriminate & Isolate** | Pinpoints raw-body HMAC mutation, slow synchronous retries, `schema_version: "2.1"` poison pills, `tnt_nordic_99` partition hotspot, and dual-write drift (Transactional Outbox). | Uses `==` on re-serialised JSON or blindly redrives a poison-pill DLQ. |
| **4. Act, Escalate & Communicate** | Rejects all 3 AI hazards, follows the 4-step gated DLQ redrive protocol, specifies dual-secret rotation, and writes a clear blame-free customer reply. | Advises disabling HMAC verification or running heavy SMTP/PDF tasks synchronously inside a webhook handler. |
