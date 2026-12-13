# Lab 3: Multi-Tenant Triage, HAR Sanitization, Follow-the-Sun Handover, and KCS Capture

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 3, §3.9, *Support queue and handover*, page 40 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 3: The Support Operating Model

- **Validation Tag:** `[TABLETOP]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline tabletop exercise using 100% synthetic data; no cloud account required)
- **Prerequisites:** Read Chapter 3, especially §3.2–§3.7.
- **Synthetic Data Notice:** All customer names, domains (`.example`, RFC 2606), tenant identifiers (`tnt_meridian_01`, `tnt_nordic_04`, `tnt_solstice_09`), ticket numbers (`CASE-2026-0718`, `CASE-2026-0719`, `CASE-2026-0720`), session tokens (`SYNTH_SESSION_COOKIE_...`), and PII placeholders are 100% synthetic. Never paste live customer secrets or real personal data into notes or AI tools.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this tabletop lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Separate objective technical severity from scheduling priority and initial response SLOs from resolution guarantees across three competing tickets in a multi-tenant SaaS queue.
2. **Collect and verify:** Audit an unsafe, unredacted browser HAR and ticket excerpt under GDPR data minimisation (`Art. 5(1)(c)`), informed consent (`Art. 4(11)`), and NIST `AC-6` least-privilege rules.
3. **Discriminate and isolate:** Formulate competing hypotheses, use negative evidence to rule out false leads, and distinguish correlation from causation during a multi-tenant outage (`CASE-2026-0718`).
4. **Act, escalate, and communicate:** Draft a crisp 5-part Follow-the-Sun (EMEA → Americas) handover brief, frame an initial KCS Solve Loop capture, and catch/correct a flawed AI-generated handover draft.

---

## Synthetic Queue & Artefacts (`app.kestrel-saas.example`)

You are on the **EMEA Cloud Support shift** for **Kestrel Workbooks** (`app.kestrel-saas.example`, pooled EU web/API tier + logically partitioned tenant databases). It is **`15:25 UTC`** on Friday. Your shift ends at **`16:30 UTC`**, when the Americas hub takes over.

### Artefact 1: Three Competing Tickets in Your Queue

| Ticket ID | Tenant / Plan | Customer-Selected Tier | Customer Summary (`15:20 UTC`) | Verified Internal Telemetry (`15:25 UTC`) |
|---|---|---|---|---|
| **`CASE-2026-0718`** | Meridian Supply (`tnt_meridian_01`, `meridian-supply.example`): Enterprise | P1 / Critical | *"Quarter-end PDF workbook exports hang for 90s and fail with `504 Gateway Timeout`! Audit filing due at `18:00 UTC`!"* (Note: Meridian rotated its corporate proxy at `14:30 UTC`; Kestrel deployed export-worker `v4.6.2` at `14:55 UTC`.) | EU `/v1/exports/pdf` shows elevated `504`s for `tnt_meridian_01` **and** a second unrelated EU tenant (`tnt_nordic_04`) starting `15:02 UTC`. Interactive `/v1/workbooks` reads remain `99.99%` healthy. |
| **`CASE-2026-0719`** | Solstice Retail (`tnt_solstice_09`, `solstice-retail.example`): Enterprise | P1 / Critical | *"Our staging CI pipeline failed after we changed an experimental webhook script. We have a Monday sales demo; guarantee a permanent fix in 2 hours!"* | Staging environment only; production workspace (`tnt_solstice_09`) has `0.00%` error rate and `100%` uptime. |
| **`CASE-2026-0720`** | Meridian Supply (`tnt_meridian_01`): Enterprise | P3 / Normal | *"Can you check whether we can grant our automation bot IAM permission to open cases programmatically via API without giving it billing or production write access?"* | Standard API/IAM scoping question; zero service impairment. |

### Artefact 2: Leaky Ticket Attachment & HAR Excerpt (`CASE-2026-0718`)

Meridian's analyst urgently uploads an **unredacted** HAR snippet (`meridian_raw_export.har`) plus an inline ticket note:

```json
{
  "request": {
    "method": "POST",
    "url": "https://app.kestrel-saas.example/v1/exports/pdf?workbook_id=wb_q4_close",
    "headers": [
      {"name": "Host", "value": "app.kestrel-saas.example"},
      {"name": "Cookie", "value": "kestrel_sid=SYNTH_LIVE_SESSION_99182; csrf=SYNTH_CSRF_7721"},
      {"name": "Authorization", "value": "Bearer SYNTH_JWT_HEADER.SYNTH_PAYLOAD.SYNTH_SIG"},
      {"name": "X-Customer-Email", "value": "anna.lindholm@meridian-supply.example"}
    ],
    "postData": {
      "text": "{\"account_iban\":\"NL00EXAM0123456789\",\"employee_tax_id\":\"SYNTH-TAX-88412\",\"format\":\"pdf\"}"
    }
  },
  "response": {
    "status": 504,
    "headers": [
      {"name": "x-request-id", "value": "req-syn-7741"},
      {"name": "date", "value": "Fri, 11 Dec 2026 15:18:42 GMT"}
    ]
  },
  "timings": {"dns": 12, "connect": 28, "ssl": 41, "wait": 90004, "receive": 1}
}
```

### Artefact 3: Flawed AI-Drafted Follow-the-Sun Handover (16:20 UTC)
At 15:58 UTC, Kestrel SRE rolled back v4.6.2 → v4.6.1, and /v1/exports/pdf errors dropped to 0.00% at 16:01 UTC. At 16:20 UTC, a tired engineer pastes raw ticket notes into an AI assistant to save time. The AI outputs:

"Handover for CASE-2026-0718: Root cause confirmed; Meridian Supply's 14:30 UTC corporate proxy change broke Kestrel's EU PDF exports, also taking down Nordic Logistics (tnt_nordic_04). Tell Meridian to fix their firewall and promise them a permanent patch in 15 minutes. Full raw trace meridian_raw_export.har (with kestrel_sid and employee IBAN) has been posted in #eng-general for debugging. Close the ticket now since the chart looks green."

## Part 1: Severity vs. Priority Triage Matrix (Artefact 1)
For each of the three tickets (CASE-2026-0718, CASE-2026-0719, CASE-2026-0720), complete the triage table below:

Assign the appropriate Objective Severity (production impact) and Queue Priority (impact × urgency), explaining any severity adjustment required.

State whether the customer's requested entitlement covers an initial response target or a guaranteed 2-hour resolution deadline, and how you communicate that boundary cleanly.

For CASE-2026-0718, name the two competing hypotheses, identify the negative evidence that falsifies one of them, and state whether you should disclose tnt_nordic_04 to Meridian Supply.

For CASE-2026-0720, state the least-privilege principle governing programmatic case-creation APIs (e.g., AWS Support CreateCase IAM scoping).

## Part 2: HAR Sanitization & Privacy Hygiene Audit (Artefact 2)
Identify every privacy or security leak inside Artefact 2 (list at least 4 distinct sensitive fields).

Produce a clean, sanitized version of Artefact 2 that preserves 100% of the diagnostic signal (method, url path, status, x-request-id, date, timings) while stripping 100% of session secrets and unnecessary personal/financial data in alignment with GDPR data minimisation (Art. 5(1)(c)), informed consent (Art. 4(11)), and browser-trace sanitization best practices.

Explain what the sanitized HAR timings prove; and what they do NOT prove (wait: 90004 ms + status: 504 + x-request-id: req-syn-7741).

Immediate containment step: What internal operational action must you take immediately after discovering Meridian uploaded raw session cookies and IBAN/tax-ID data to the ticket?

## Part 3: Five-Part Follow-the-Sun Handover & KCS Solve Loop Capture
Assume it is 16:25 UTC (5 minutes before EMEA → Americas transition):

Write a concise, one-screen 5-part Follow-the-Sun handover note for CASE-2026-0718 containing: (1) Current status & business impact, (2) Confirmed facts with UTC timestamps & IDs, (3) Hypotheses ruled out, (4) Active verification / next concrete action, and (5) Next customer update deadline in UTC.

Swarming vs. tiered handoff check: Explain why Kestrel Support should retain single-case ownership while swarming with SRE/Engineering rather than transferring CASE-2026-0718 out of support into a blind L2/L3 queue, and note one Google SRE on-call sustainability cap that keeps 24×7 shifts healthy.

Initial KCS Solve Loop capture: Draft a brief, sanitized modular KCS article outline (Issue, Environment, Resolution, Cause: strictly zero customer names, tenant IDs, IBANs, or session tokens) capturing what was learned from v4.6.2.

## Part 4: Auditing the Flawed AI Handover Draft (Artefact 3)
Identify all five technical, privacy, confidentiality, or operational errors inside Artefact 3's AI-generated handover draft.

Write a 2-sentence safe AI-usage rule for support handovers covering pre-prompt redaction and human verification.

## Part 5: Self-Verification and Cleanup
Compare your completed worksheets, sanitized JSON, handover note, and AI audit against labs/CH03/answers.md.

Cleanup: Because this is a [TABLETOP] $0 exercise using strictly synthetic data, no cloud resources or local containers were provisioned and no teardown is required.
