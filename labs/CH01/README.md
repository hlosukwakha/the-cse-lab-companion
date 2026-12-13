# Lab 1: Mapping Ownership, Access, and Evidence Across Three Operating Models

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 1, §1.9, *Ownership, access and evidence*, page 15 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 1: From Data Center Support to Cloud Support

- **Validation Tag:** `[TABLETOP]`
- **Estimated Time:** 30–45 minutes
- **Cloud Cost:** `$0` (no cloud account, live infrastructure, or billing required)
- **Prerequisites:** Read Chapter 1, especially §1.2–§1.6.
- **Synthetic Data Notice:** All company names, hostnames (`.example`, RFC 2606), private address ranges (`10.40.10.0/24`, `10.140.0.0/16`), documentation ASNs (`64496`, `64497`, RFC 5398), and tenant identifiers (`tnt_meridian_01`) are 100% synthetic. Never paste live customer secrets, account IDs, or personal data into lab notes.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this tabletop lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Separate provider-owned versus customer-owned layers across on-premises data center, hybrid cloud IaaS, and multi-tenant SaaS environments.
2. **Collect and verify:** Choose safe, customer-mediated diagnostic artefacts before requesting elevated Just-in-Time (JIT) provider access, and include explicit redaction guidance.
3. **Discriminate and isolate:** Formulate the first discriminating checks that separate host/platform impairment, hybrid connectivity drops, shared-pool noisy-neighbor contention, and customer-side proxy or configuration faults.
4. **Act, escalate, and communicate:** Identify and rewrite two realistic support anti-patterns; an insecure standing-access request and a misrouted custom-code demand; while respecting support, SRE, and advisory role boundaries.

---

## Scenario Brief

It is **`08:45 UTC` on Monday**. Users open an urgent support ticket reporting the exact same surface symptom:

> *"Our web portal is returning HTTP `503 Service Unavailable` and timing out whenever teams try to load Monday morning reports."*

You will trace this single outage across three operating models anchored in our recurring fictional environments:

1. **Model 1: Northbridge Freight Logistics On-Premises Data Center (`dc-ams-01`):**
   - Customs portal (`portal.northbridge-freight.example`) running on two Linux VMs inside Amsterdam data center `dc-ams-01` (`10.40.10.0/24`, ASN `64496`) behind a local hardware load balancer and local database host.
2. **Model 2: Northbridge Freight Logistics Hybrid Cloud IaaS (`vpc-prod-eu`):**
   - Web tier and database migrated onto cloud IaaS virtual machines inside `vpc-prod-eu` (`10.140.0.0/16`, ASN `64497`), fronted by a managed cloud load balancer, calling a legacy customs lookup service back in `dc-ams-01` over a site-to-site IPsec VPN.
   - Evaluate this model from **both** perspectives: a customer-side Cloud Operations engineer at Northbridge and a provider-side Cloud Support Engineer at the cloud hyperscaler.
3. **Model 3: Kestrel Workbooks Multi-Tenant SaaS (`app.kestrel-saas.example`):**
   - Multi-tenant B2B financial-reporting SaaS built on a **bridge isolation model** (shared **pooled** EU web/API tier paired with logically partitioned tenant databases).
   - Enterprise customer **Meridian Supply** (`tnt_meridian_01`, `meridian-supply.example`) opens the ticket; you are a **provider-side Cloud Support Engineer** at Kestrel Workbooks.

---

## Part 1: Ownership, Access, and Evidence Mapping Worksheet

Complete the three worksheets below before consulting [worked solutions](answers.md). Write concise, concrete answers; name exact roles, access controls, and diagnostic artefacts rather than vague phrases like *"check logs."*

### Exercise 1A: Stack Ownership Matrix

For each stack layer, record whether ownership sits with the **Customer**, the **Provider**, or is **Shared** (and state what each side owns when shared):

| Stack Layer | Model 1: On-Premises (`dc-ams-01`) | Model 2: Hybrid IaaS (`vpc-prod-eu`) | Model 3: Multi-Tenant SaaS (`app.kestrel-saas.example`) |
|---|---|---|---|
| Physical servers, power, cooling & hypervisor | _[Your answer]_ | _[Your answer]_ | _[Your answer]_ |
| Network fabric, routing & firewalls/VPN | _[Your answer]_ | _[Your answer]_ | _[Your answer]_ |
| Guest OS & runtime patching | _[Your answer]_ | _[Your answer]_ | _[Your answer]_ |
| Application code & dependencies | _[Your answer]_ | _[Your answer]_ | _[Your answer]_ |
| User identities, endpoints, tenant config & customer data | _[Your answer]_ | _[Your answer]_ | _[Your answer]_ |

### Exercise 1B: Access Paths & Privacy Boundaries

Answer the following four questions for **Model 2 (Hybrid IaaS)** and **Model 3 (Multi-Tenant SaaS)**:

1. **Customer-side VM access (Model 2):** Why should Northbridge's engineers avoid opening inbound SSH port `22` to the public internet or distributing static bastion SSH keys, and what identity-bound pattern replaces it?
2. **Provider-side visibility limit (Model 2):** Does a hyperscaler Cloud Support Engineer have default shell access to Northbridge's IaaS VMs or database contents? Name the auditable, customer-approved JIT control used if elevated access is genuinely required on **AWS**, **Microsoft Azure**, and **Google Cloud** (noting one key operational detail for each without treating them as identical).
3. **Two-sided SaaS blindness (Model 3):** List two components Kestrel Support **can** inspect directly and two components on Meridian Supply's side that Kestrel Support **cannot** see directly.
4. **Customer-mediated evidence request (Model 3):** Draft a 3-bullet evidence request to Meridian Supply's IT administrator specifying the exact artefacts needed for the `08:45 UTC` `503` failures; including a clear redaction reminder.

### Exercise 1C: First Discriminating Checks

For each model, state **two concrete, read-only discriminating checks** you would run (or request) in the first 5 minutes to locate the fault boundary; and explain what a positive versus negative result rules out:

1. **Model 1 (`dc-ams-01`):** _[Your two checks and how each narrows the fault]_
2. **Model 2 (`vpc-prod-eu`):** _[Your two checks separating physical-host/platform issues, load-balancer vs. app-server `503`s, and hybrid IPsec VPN timeouts]_
3. **Model 3 (`app.kestrel-saas.example` / `tnt_meridian_01`):** _[Your blast-radius check for the pooled web tier and your tenant-vs-corporate-proxy check; note one strict confidentiality rule if a noisy-neighbor event is confirmed]_

---

## Part 2: Escalation & Access Anti-Pattern Critique

Read both flawed draft replies below. For each draft:
1. Identify **every technical, security, privacy, or role-boundary mistake** made by the support engineer.
2. Rewrite the draft into a **safe, accurate, concise cloud support response** (4–6 sentences max).

### Anti-Pattern A: Model 2 (Northbridge Hybrid IaaS Ticket)

> **Draft reply from a provider-side Cloud Support Engineer:**
> *"Hi Northbridge team, since your portal is returning 503 errors, please create a temporary IAM user with `AdministratorAccess` and attach the access key ID and secret key to this ticket; or open TCP port 22 on your web VMs to `0.0.0.0/0` and send me the `.pem` private key; so I can log into your Linux servers, read `/var/log/`, and fix your web service quickly."*

- **Mistakes identified:** _[List at least 3 distinct violations]_
- **Your safe rewrite:** _[Write a customer-mediated, privacy-safe reply]_

### Anti-Pattern B: Model 3 (Kestrel Workbooks SaaS Ticket)

> **Incoming ticket from a Meridian Supply developer (marked Priority 1):**
> *"We need to migrate five years of historical ERP ledgers into Kestrel Workbooks before our audit on Friday. Please write a custom Python ETL script to transform our CSV exports into your API schema and run the migration for us."*
>
> **Draft reply from a junior Cloud Support Engineer:**
> *"Hi Meridian team, I've marked this as a P1 outage and escalated it straight to our Site Reliability Engineering (SRE) team so they can write your custom Python migration script and run the 5-year import by Thursday."*

- **Mistakes identified:** _[List at least 3 role-boundary, scope, or expectation mistakes]_
- **Your safe rewrite:** _[Write a constructive, accurate reply that sets clear break-fix boundaries and routes to the right partner roles]_

---

## Part 3: Self-Verification and Cleanup

1. Compare your completed worksheets and rewrites against the worked solutions and 4-level competency rubric in [worked solutions](answers.md).
2. **Cleanup:** Because this is a `[TABLETOP]` `$0` exercise using strictly synthetic data, no cloud resources or local containers were provisioned and no teardown is required.
