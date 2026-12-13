# Lab 3 Answer Key & Rubric: Multi-Tenant Triage, HAR Sanitization, Follow-the-Sun Handover, and KCS Capture

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 3, §3.9, *Support queue and handover*, page 40.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. 0718: high severity and urgent priority because production exports are affected; 0719: lower severity but time-sensitive staging request; 0720: guidance, low severity. Apply the actual entitlement; response target is not a resolution promise.
2. Remove Authorization, cookies, tokens in URLs/bodies, unnecessary identifiers, IBAN and tax data. Retain method, sanitised path, status, correlation ID and timings; inspect the full HAR before sharing.
3. At 16:30 UTC report mitigated export failure, verified rollback at 15:58 and recovery metrics, proxy hypothesis ruled out as primary cause by independent tenant impact, confirm two exports, next update 17:00 UTC. Keep tenant details confidential.
4. KCS note: issue (export 504), environment (affected exporter version), resolution (approved rollback/workaround), suspected cause pending verification. One case owner remains accountable while specialists swarm.

**Local verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed.

## Extended lab solutions

Chapter: Chapter 3: The Support Operating Model


Validation Tag: [TABLETOP] ($0 cost, 100% synthetic data)


## Part 1: Worked Solutions: Severity vs. Priority Triage Matrix
| Ticket ID | Calibrated Severity & Priority | Rationale, Entitlement Boundary & Immediate Action |
| --- | --- | --- |
| CASE-2026-0718 | High / Production System Impaired (P1/P2 escalation threshold) | Active multi-tenant production feature failure (/v1/exports/pdf 504s) blocking an urgent 18:00 UTC regulatory audit filing. Maintain high priority, swarm immediately with Kestrel SRE/Engineering to mitigate first [[50](../../REFERENCES.md#reference-50), [43](../../REFERENCES.md#reference-43)], and keep initial response & update cadences tight [[38](../../REFERENCES.md#reference-38), [39](../../REFERENCES.md#reference-39)]. |
| CASE-2026-0719 | Lower Severity (Non-Production / Staging: e.g., System Impaired / Severity B–C / P3); communicate urgency empathetically without P1 misallocation | Production is 100% healthy (0.00% errors); a broken staging script does not meet Production System Down / Critical criteria [[38](../../REFERENCES.md#reference-38), [17](../../REFERENCES.md#reference-17)]. Acknowledge Monday's demo deadline empathetically, adjust severity transparently [[52](../../REFERENCES.md#reference-52), [39](../../REFERENCES.md#reference-39)], clarify that support plans commit to initial response targets; not guaranteed 2-hour resolution deadlines [[38](../../REFERENCES.md#reference-38), [17](../../REFERENCES.md#reference-17)], and request exact reproduction logs/config upfront [[45](../../REFERENCES.md#reference-45), [46](../../REFERENCES.md#reference-46), [47](../../REFERENCES.md#reference-47)]. |
| CASE-2026-0720 | General Guidance / Severity C / P4 (Low) | Zero service impairment; standard architectural/API configuration question. Answer clearly with least-privilege IAM policy guidance [[38](../../REFERENCES.md#reference-38)]. |
Additional Checks (CASE-2026-0718 & CASE-2026-0720)
Competing hypotheses & negative evidence (CASE-2026-0718):

Competing hypotheses: (H1) Regression in Kestrel export-worker v4.6.2 deployed at 14:55 UTC; (H2) Meridian's 14:30 UTC corporate proxy rule change; (H3) Shared PDF rendering dependency saturation unrelated to v4.6.2.

Negative evidence: Independent 504 failures affecting a second EU tenant outside Meridian's network falsify H2 as the primary cause, and 99.99% healthy /v1/workbooks reads rule out a full EU cluster outage [[51](../../REFERENCES.md#reference-51)].

Confidentiality rule: Never reveal tnt_nordic_04 or any peer customer's identity to Meridian Supply; state only that elevated 504 errors have been confirmed on the EU PDF export endpoint.

Least-privilege programmatic case creation (CASE-2026-0720):

Per NIST SP 800-53 Rev. 5 Control AC-6 (Least Privilege) [[54](../../REFERENCES.md#reference-54)], scope the automation identity strictly to case-management actions (such as AWS Support CreateCase / DescribeCases via dedicated IAM identity-based support policies) without granting billing modification or unrelated production infrastructure write permissions [[40](../../REFERENCES.md#reference-40), [41](../../REFERENCES.md#reference-41)].

## Part 2: Worked Solutions: HAR Sanitization & Privacy Hygiene Audit
1. Sensitive Fields Leaked in Artefact 2
Cookie: kestrel_sid=SYNTH_LIVE_SESSION_99182; csrf=SYNTH_CSRF_7721: live session and CSRF tokens enabling session hijacking [[49](../../REFERENCES.md#reference-49)].

Authorization: Bearer SYNTH_JWT_HEADER.SYNTH_PAYLOAD.SYNTH_SIG: active bearer credential [[48](../../REFERENCES.md#reference-48)].

X-Customer-Email: anna.lindholm@meridian-supply.example: unnecessary personal identifier [[55](../../REFERENCES.md#reference-55)].

account_iban (NL00EXAM0123456789) and employee_tax_id (SYNTH-TAX-88412): regulated financial and personal data unnecessary for diagnosing a 504 timeout [[55](../../REFERENCES.md#reference-55), [48](../../REFERENCES.md#reference-48)].

2. Properly Sanitized HAR Excerpt

```json
{
  "request": {
    "method": "POST",
    "url": "https://app.kestrel-saas.example/v1/exports/pdf?workbook_id=wb_q4_close",
    "headers": [
      {"name": "Host", "value": "app.kestrel-saas.example"},
      {"name": "Cookie", "value": "[REDACTED]"},
      {"name": "Authorization", "value": "[REDACTED]"},
      {"name": "X-Customer-Email", "value": "[REDACTED]"}
    ],
    "postData": {
      "text": "{\"account_iban\":\"[REDACTED]\",\"employee_tax_id\":\"[REDACTED]\",\"format\":\"pdf\"}"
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

(Retains 100% of diagnostic signal while obeying GDPR Art. 5(1)(c) data minimisation, Art. 4(11) informed consent boundaries, and sanitized HAR export guidance [[55](../../REFERENCES.md#reference-55), [48](../../REFERENCES.md#reference-48), [49](../../REFERENCES.md#reference-49)].)

3. What the Sanitized HAR Proves: and Does NOT Prove
Proves: DNS (12 ms), TCP connect (28 ms), and TLS (41 ms) succeeded rapidly; the request reached Kestrel's edge (x-request-id: req-syn-7741 generated at 15:18:42 GMT); and the edge gateway waited 90,004 ms before returning HTTP 504 Gateway Timeout.

Does NOT prove: Why the upstream export worker stalled (for example, deadlock in v4.6.2 vs. slow database query vs. downstream PDF renderer queue); isolating the internal cause requires correlating req-syn-7741 inside Kestrel's backend logs [[51](../../REFERENCES.md#reference-51), [49](../../REFERENCES.md#reference-49)].

4. Immediate Containment Action
Trigger the internal ticket-attachment redaction/purge workflow immediately to delete the unredacted HAR containing live session cookies and EU personal/financial data, advise Meridian's analyst to rotate/invalidate the exposed session and bearer token immediately, and instruct them to use browser sanitized HAR export for future uploads [[48](../../REFERENCES.md#reference-48), [49](../../REFERENCES.md#reference-49), [55](../../REFERENCES.md#reference-55)].

## Part 3: Worked Solutions: Five-Part FTS Handover, Swarming & KCS Capture
1. Model 5-Part Follow-the-Sun Handover Note (16:25 UTC, EMEA → Americas)
1. Current status & business impact: Mitigated multi-tenant EU /v1/exports/pdf 504 failure (CASE-2026-0718) affecting Meridian Supply (tnt_meridian_01) ahead of their 18:00 UTC audit deadline; monitoring stability prior to customer-confirmed closure.

2. Confirmed facts (UTC & IDs): 504s began at 15:02 UTC (after 14:55 UTC v4.6.2 rollout); correlated Meridian failure x-request-id: req-syn-7741 (15:18:42Z, wait: 90004 ms); SRE rolled back v4.6.2 → v4.6.1 at 15:58 UTC; EU /v1/exports/pdf errors dropped to 0.00% at 16:01 UTC. Unredacted HAR purged per privacy SOP; token rotation advised.

3. Hypotheses ruled out: Meridian's 14:30 UTC corporate proxy change (falsified by independent peer EU tenant impact + edge x-request-id arrival) and full EU cluster/DB outage (/v1/workbooks stayed 99.99% healthy).

4. Active verification / next concrete action: Confirm two clean end-to-end PDF export runs from Meridian Supply (tnt_meridian_01) before proposing closure [[52](../../REFERENCES.md#reference-52)]; link CASE-2026-0718 to Product Engineering's v4.6.2 defect ticket and complete KCS article validation.

5. Next customer update deadline (UTC): 17:00 UTC (mandatory before Meridian's 18:00 UTC audit filing) [[42](../../REFERENCES.md#reference-42)].

2. Swarming & On-Call Sustainability
Why swarming beats rigid tier handoffs: Under collaborative swarming principles (Consortium for Service Innovation), keeping single-case ownership while pulling SRE/Engineering directly into the live investigation eliminates multi-tier queue delays, prevents context loss, and stops customers from repeating symptoms to three different tiers [[43](../../REFERENCES.md#reference-43)].

Sustainable on-call guardrail: Google SRE's Being On-Call guidance caps operational load at <= 50% of engineering time, limits on-call time to <= 25%, and targets sustainable paging budgets (such as <= 2 incidents per 12-hour shift) so global FTS engineers remain accurate under pressure [[53](../../REFERENCES.md#reference-53)].

3. Sanitized Initial KCS Solve Loop Capture (Paraphrased Concepts: Zero Customer Data)
Issue: EU PDF workbook exports hang for ~90 seconds and return HTTP 504 Gateway Timeout, while interactive workbook viewing continues normally.

Environment: Multi-tenant SaaS EU cluster running export-worker release v4.6.2 behind a 90-second gateway timeout.

Resolution: Roll back export-worker deployment from v4.6.2 to v4.6.1 via SRE incident workflow; verify /v1/exports/pdf 5xx rate returns to 0.00% and confirm customer export completion.

Cause (Pending Engineering Verification): Regression introduced in export-worker v4.6.2 (link internal defect reference only in internal-audience metadata; publish sanitized external version only after validation) [[44](../../REFERENCES.md#reference-44)].

## Part 4: Worked Solutions: Auditing the Flawed AI Handover Draft
1. Five Errors Caught in Artefact 3
Fabricated root cause ignoring negative evidence: Blames Meridian's 14:30 UTC proxy edit even though an independent EU tenant failed simultaneously and x-request-id proved traffic reached Kestrel's edge [[51](../../REFERENCES.md#reference-51)].

Tenant confidentiality breach: Exposes another customer's name and tenant ID (Nordic Logistics / tnt_nordic_04) inside Meridian's case context.

Severe privacy & least-privilege violation: Posts an unredacted HAR file containing live session cookies (kestrel_sid) and EU IBAN/tax data into a broad #eng-general Slack channel, breaching GDPR Art. 5(1)(c), NIST AC-6, and browser-trace privacy rules [[55](../../REFERENCES.md#reference-55), [54](../../REFERENCES.md#reference-54), [48](../../REFERENCES.md#reference-48), [49](../../REFERENCES.md#reference-49)].

Unsupported resolution ETA: Instructs support to promise a permanent patch "in 15 minutes" without engineering verification [[38](../../REFERENCES.md#reference-38)].

Premature ticket closure without customer verification: Orders closing the case solely because "the chart looks green" before confirming Meridian's actual exports succeed ahead of their 18:00 UTC deadline [[45](../../REFERENCES.md#reference-45), [52](../../REFERENCES.md#reference-52)].

2. Safe AI Handover Rule
Redact all customer PII, session cookies, tokens, and peer-tenant identifiers before prompting an approved enterprise AI tool. Independently verify every timestamp, hypothesis, and next-step claim in an AI-drafted handover against live case telemetry before posting internally or replying to a customer.

## Part 5: Four-Level Competency Self-Assessment Rubric
| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
| --- | --- | --- |
| 1. Orient & Bound | Correctly calibrates severity vs. priority across all 3 tickets (CASE-2026-0718/0719/0720), separates initial response SLOs from resolution guarantees, and applies AC-6 least privilege to Support APIs. | Leaves a staging script bug at P1/Critical or promises a guaranteed 2-hour fix. |
| 2. Collect & Verify | Redacts all 4 leaked sensitive fields (Cookie, Authorization, X-Customer-Email, account_iban/employee_tax_id), keeps diagnostic timings/headers intact, and triggers immediate ticket-attachment purge + token rotation. | Leaves session cookies or IBANs intact or fails to explain what wait: 90004 ms does and does not prove. |
| 3. Discriminate & Isolate | Uses peer-tenant negative evidence to falsify the corporate-proxy theory without leaking tnt_nordic_04, and catches all 5 defects in the AI handover draft. | Accepts the AI's proxy-blame conclusion or overlooks premature closure/confidentiality leaks. |
| 4. Act, Escalate & Communicate | Produces a complete, one-screen 5-part FTS handover with explicit 17:00 UTC customer deadline and a 100%-sanitized KCS Solve Loop outline. | Writes a vague handover missing ruled-out hypotheses/UTC deadlines or embeds customer PII into the KCS outline. |
