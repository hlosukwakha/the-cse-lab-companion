# Lab 1 Answer Key & Rubric: Mapping Ownership, Access, and Evidence

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 1, §1.9, *Ownership, access and evidence*, page 15.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Use six rows: physical host, guest OS, network, application, identity and data. On-premises: customer owns all six; IaaS: provider host, customer guest/app/identity/data, shared network fabric and configuration; SaaS: provider host/guest/app/network fabric, customer identity/data and client configuration, shared service boundaries.
2. Use authorised local read-only access for on-premises (pool health, host metrics, logs); brokered scoped IaaS access (target health, flow logs, status checks); SaaS APIs/customer evidence (request ID, UTC timestamp, redacted HAR).
3. Compare unhealthy load-balancer targets with an upstream dependency failure; correlate a failing request ID and target health/edge logs without mutation. A missing log alone does not establish non-arrival.
4. Please send one failing request's UTC timestamp, request ID, redacted response and relevant scoped evidence. Do not send administrator keys or credentials. If needed, use an approved time-limited access request.

**Local verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed.

## Extended lab solutions

- **Chapter:** Chapter 1: From Data Center Support to Cloud Support

- **Validation Tag:** `[TABLETOP]` (`$0` cost, 100% synthetic data)


---

## Part 1: Worked Solutions: Ownership, Access, and Evidence Map

### Solution 1A: Stack Ownership Matrix

| Stack Layer | Model 1: On-Premises (`dc-ams-01`) | Model 2: Hybrid IaaS (`vpc-prod-eu`) | Model 3: Multi-Tenant SaaS (`app.kestrel-saas.example`) |
|---|---|---|---|
| **Physical servers, power, cooling & hypervisor** | **Customer** (Northbridge IT owns rack hardware, power, cooling, and hypervisor cluster). | **Provider** (Hyperscaler manages physical data center, host hardware, and virtualization layer) [[4](../../REFERENCES.md#reference-4), [5](../../REFERENCES.md#reference-5)]. | **Provider** (Kestrel Workbooks and its underlying cloud provider own all physical and virtual host layers) [[3](../../REFERENCES.md#reference-3)]. |
| **Network fabric, routing & firewalls/VPN** | **Customer** (Northbridge owns LAN switches, hardware load balancer, and internal routing; external ISP owns WAN circuit). | **Shared**: Provider owns physical/virtual network fabric and managed load-balancer infrastructure; Customer owns VPC route tables, security groups, and the IPsec VPN customer gateway [[3](../../REFERENCES.md#reference-3), [4](../../REFERENCES.md#reference-4)]. | **Shared (edge split)**: Provider owns SaaS edge, load balancers, and internal cluster networking; Customer owns its corporate WAN, egress firewall, and forward proxy for `meridian-supply.example` [[5](../../REFERENCES.md#reference-5)]. |
| **Guest OS & runtime patching** | **Customer** (Northbridge patches Linux VMs and runtime libraries). | **Customer** (In IaaS, Northbridge owns guest OS patching, kernel tuning, and web/DB runtimes) [[3](../../REFERENCES.md#reference-3), [4](../../REFERENCES.md#reference-4)]. | **Provider** (Kestrel manages all OS, container, and runtime patching) [[3](../../REFERENCES.md#reference-3)]. |
| **Application code & dependencies** | **Customer** (Northbridge owns customs portal code and database schema). | **Customer** (Northbridge owns customs portal code, worker threads, and database queries) [[3](../../REFERENCES.md#reference-3)]. | **Provider** (Kestrel owns SaaS web/API code and database engines) [[3](../../REFERENCES.md#reference-3)]. |
| **User identities, endpoints, tenant config & customer data** | **Customer** (Northbridge owns all accounts, client endpoints, and customs data). | **Customer** (Northbridge retains data, IAM policies, encryption choices, and client endpoints) [[4](../../REFERENCES.md#reference-4), [5](../../REFERENCES.md#reference-5)]. | **Customer** (Meridian Supply, `tnt_meridian_01`, always retains user accounts/IdP settings, client browsers/endpoints, tenant configuration, and uploaded workbook data within Kestrel's guardrails) [[5](../../REFERENCES.md#reference-5), [13](../../REFERENCES.md#reference-13)]. |

> **Key Principle Check:** Across AWS (*Security of vs. in the Cloud* [[4](../../REFERENCES.md#reference-4)]), Microsoft Azure (four always-retained customer domains: information/data, endpoints, accounts/identities, and access management [[5](../../REFERENCES.md#reference-5)]), and Google Cloud (*Shared Fate* [[13](../../REFERENCES.md#reference-13)]), higher abstraction removes OS/hardware toil **without ever removing customer accountability for data, identities, endpoints, or configuration** [[6](../../REFERENCES.md#reference-6)].

---

### Solution 1B: Access Paths & Privacy Boundaries

1. **Customer-side VM access (Model 2):**
   - Exposing inbound TCP port `22` on the public internet or sharing static jump-host SSH keys widens the attack surface and complicates audit trails.
   - Instead, customer-side teams use identity-bound, brokered session access such as **AWS Systems Manager Session Manager**, which delivers auditable interactive shell and CLI management governed by IAM policies over an outbound agent connection; removing open inbound ports, bastion hosts, and static SSH keys [[1](../../REFERENCES.md#reference-1)].

2. **Provider-side visibility limit & auditable JIT controls (Model 2):**
   - **No.** Provider-side Cloud Support Engineers hold **no standing unrestricted shell or data access** to customer VMs, databases, or buckets; customers retain ownership and control of their content [[2](../../REFERENCES.md#reference-2)].
   - If elevated service-level access is genuinely required after exhausting customer-supplied telemetry, each hyperscaler enforces a distinct customer-approved JIT workflow (book reference baseline: December 2026):
     - **AWS: Support Authorization (Support Permits):** Scoped to explicit actions (for example, `rds:ReadClusterData` or `rds:ViewQueryLogsWithParameters`) and resource ARNs, signed with a customer-managed AWS KMS `ECC_NIST_P384` (`SIGN_VERIFY`) key, optionally bounded by `allowAfter`/`allowBefore` windows, automatically moved to `INACTIVE` upon case closure, and logged via EventBridge and CloudTrail [[10](../../REFERENCES.md#reference-10)].
     - **Microsoft Azure: Customer Lockbox:** Routes an explicit Approve/Deny request to the customer's designated approver (Developer plan and higher); unanswered requests expire after 12 hours with zero access, approved access auto-revokes after the requested window (up to 4 hours in Purview/M365 Lockbox workflows), and all events log to Azure Activity Logs or Microsoft Entra audit logs [[11](../../REFERENCES.md#reference-11)].
     - **Google Cloud: Access Transparency & Access Approval:** Access Transparency records near real-time audit logs whenever Google personnel access customer content for valid support reasons, while Access Approval enforces a cryptographic customer-approval gate bound to justification, resource scope, and expiry [[12](../../REFERENCES.md#reference-12)].

3. **Two-sided SaaS blindness (Model 3):**
   - **Kestrel Support CAN inspect directly:** Kestrel's pooled EU edge/API logs filtered by `tnt_meridian_01`, pooled cluster CPU/latency/error metrics, recent deployment history, and tenant-level rate-limit or database health telemetry [[8](../../REFERENCES.md#reference-8), [7](../../REFERENCES.md#reference-7)].
   - **Kestrel Support CANNOT inspect directly:** Meridian Supply's (`meridian-supply.example`) corporate forward proxy or egress firewall, client browser extensions/endpoints, or internal identity provider configuration [[5](../../REFERENCES.md#reference-5)].

4. **Model customer-mediated evidence request (Model 3):**
   - *"To isolate the `08:45 UTC` HTTP `503` errors quickly, please share:"*
     - Exact **UTC timestamps** (down to the second) and affected report URLs for 1–2 failing requests;
     - The **`x-request-id`** (or correlation) response header and full HTTP response status/body from one failing request;
     - A **sanitized browser HAR capture** reproducing the error; **please redact passwords, session cookies, bearer tokens, and any unnecessary personal or financial data** before attaching it to the case [[7](../../REFERENCES.md#reference-7)].

---

### Solution 1C: First Discriminating Checks

1. **Model 1: On-Premises (`dc-ams-01`):**
   - **Check 1 (Load balancer vs. backend host loopback):** Inspect the hardware load balancer pool health and query `portal.northbridge-freight.example` directly on loopback (`127.0.0.1`) on both Linux VMs. *Interpretation:* Healthy loopback + unhealthy pool isolates a load-balancer health-check or network-ACL fault; failing loopback isolates the application/database tier.
   - **Check 2 (Host & DB resource/log check):** Inspect hypervisor CPU readiness/storage latency and tail `/var/log/` on the web and database hosts for connection exhaustion or disk errors.

2. **Model 2: Hybrid Cloud IaaS (`vpc-prod-eu`):**
   - **Check 1 (Platform health vs. load-balancer target health):** Check the cloud provider's regional health dashboard and VM system status checks (reducing the likelihood of an underlying physical-host impairment), then inspect managed load-balancer metrics and target health. *Interpretation:* `503` emitted by the load balancer with zero healthy targets points to failing health checks, security-group blocks, or crashed web daemons; `503` proxied from healthy targets points to upstream application saturation.
   - **Check 2 (Hybrid IPsec VPN & VPC Flow Logs):** Inspect the site-to-site IPsec VPN tunnel state (`vpc-prod-eu` ASN `64497` ↔ `dc-ams-01` ASN `64496`) and VPC Flow Logs for rejected or unanswered traffic to `10.40.10.0/24`. *Interpretation:* A dropped VPN tunnel explains why web worker threads hang waiting on legacy customs lookups and trigger `503` timeouts even when the cloud VMs themselves are healthy.

3. **Model 3: Multi-Tenant SaaS (`app.kestrel-saas.example` / `tnt_meridian_01`):**
   - **Check 1 (Pooled-tier blast radius):** Query Kestrel's EU pooled web/API metrics and error logs across **all tenants** at `08:45 UTC` [[8](../../REFERENCES.md#reference-8)]. *Interpretation:* A multi-tenant `503` spike supports hypotheses of a platform rollout regression, shared dependency fault, or **noisy-neighbor** saturation [[8](../../REFERENCES.md#reference-8), [9](../../REFERENCES.md#reference-9)] → escalate immediately to Kestrel Incident Management/SRE.
   - **Check 2 (Edge arrival vs. corporate proxy isolation):** If only `tnt_meridian_01` is affected, compare Kestrel's edge logs against Meridian's sanitized HAR response headers. *Interpretation:* Zero matching requests at Kestrel's edge (or proxy-specific headers in the HAR) point to Meridian's corporate proxy returning `503`; matching requests at Kestrel's edge isolate a tenant-specific quota, report-worker saturation, or logically partitioned database bottleneck.
   - **Strict confidentiality rule:** If a noisy-neighbor tenant caused the pooled disruption, **never disclose the other tenant's name, traffic volume, or incident details** to Meridian Supply.

---

## Part 2: Worked Solutions: Anti-Pattern Critiques & Safe Rewrites

### Solution 2A: Anti-Pattern A Critique (Northbridge Hybrid IaaS)

**Violations identified:**
1. **Severe credential-handling breach:** Asking a customer to create standing `AdministratorAccess` IAM keys and paste secret keys into a support ticket violates least privilege and customer content-privacy rules [[2](../../REFERENCES.md#reference-2)].
2. **Dangerous network exposure:** Recommending `0.0.0.0/0` on TCP port `22` plus emailing a `.pem` private key exposes production servers to the public internet and bypasses secure IAM-brokered node access (such as AWS SSM Session Manager [[1](../../REFERENCES.md#reference-1)]).
3. **Inverted diagnostic sequence:** Demands invasive host access before gathering basic, non-sensitive, customer-mediated telemetry (load-balancer target health, UTC timestamps, status checks, or redacted error snippets) and ignores formal, auditable JIT access mechanisms (such as AWS Support Permits, Azure Customer Lockbox, or Google Cloud Access Approval [[10](../../REFERENCES.md#reference-10), [11](../../REFERENCES.md#reference-11), [12](../../REFERENCES.md#reference-12)]).

**Model safe rewrite:**
> *"Hi Northbridge team: thank you for reporting the HTTP 503 errors on `portal.northbridge-freight.example`. To protect your environment, please do not share IAM credentials, private keys, or open port 22 publicly. I have verified there are no active platform health events in your Region; to isolate whether the 503 is originating at the managed load balancer or your application tier, could you share: (1) the exact UTC timestamp of a failing request, (2) the load balancer's target-health state and any recent VPN tunnel status changes to `dc-ams-01`, and (3) a redacted snippet of the web service error log (removing any tokens or sensitive data)? If deeper service-level telemetry is needed later, we can use our formal, time-bound support access approval workflow."*

---

### Solution 2B: Anti-Pattern B Critique (Kestrel Workbooks SaaS)

**Violations identified:**
1. **Out-of-scope break-fix promise:** Authoring custom Python ETL migration code and executing a 5-year historical data migration sits outside reactive break-fix cloud support scope [[17](../../REFERENCES.md#reference-17)].
2. **Misrouted role boundary (SRE & Platform misuse):** Site Reliability Engineering applies software engineering to platform reliability, SLOs, and toil elimination; not bespoke customer consulting scripts [[16](../../REFERENCES.md#reference-16)]; cloud operating models separate break-fix support, internal platform operations, proactive Technical Account Managers, and Solutions Architecture / Professional Services [[14](../../REFERENCES.md#reference-14), [15](../../REFERENCES.md#reference-15), [7](../../REFERENCES.md#reference-7)].
3. **False severity & unverified timeline promise:** Marking a planned migration request as a P1 outage distorts incident queues, and promising delivery *"by Thursday"* commits another team without their agreement.

**Model safe rewrite:**
> *"Hi Meridian team: I understand Friday's audit deadline is critical for your historical ledger migration. While our break-fix Cloud Support team cannot write custom ETL migration scripts or execute data imports on your behalf, we can help you unblock API integration errors or rate-limit questions as you build it, and I am looping in your Customer Success Manager / Technical Account Manager today to connect you with Solutions Architecture or Professional Services options for hands-on migration assistance. I have adjusted the ticket priority from P1 outage to a standard advisory/enablement tracking priority so we coordinate cleanly with your account team; in the meantime, here is our bulk-import API specification and schema validation checklist."*

---

## Part 3: Four-Level Competency Self-Assessment Rubric

Use this rubric to score your completed lab responses honestly before continuing to the next chapter:

| Competency Level | Passing Evidence in Your Lab Answers | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately maps all required ownership layers across Models 1–3, distinguishing provider, customer, and shared responsibilities without false cross-cloud equivalence. | Assumes PaaS/SaaS removes customer data/identity responsibility or treats all three models identically. |
| **2. Collect & Verify** | Requests concrete, redacted customer-mediated artefacts (UTC timestamps, `x-request-id`, sanitized HAR) BEFORE considering scoped, auditable JIT access controls. | Treats elevated support access as a first step or omits secret/PII redaction guidance. |
| **3. Discriminate & Isolate** | First checks test platform health vs. load balancer vs. VPN in Model 2, and pooled multi-tenant blast radius vs. corporate proxy in Model 3 (with tenant confidentiality). | Jumps directly to one unverified guess (e.g., *"restart the web server"*) without ruling out competing layers. |
| **4. Act, Escalate & Communicate** | Catches all security/scope errors in Anti-Patterns A and B and rewrites both clearly, routing custom work cleanly away from break-fix/SRE toward TAM/CSM/SA/PS. | Accepts standing admin keys, promises unverified SRE timelines, or uses harsh/defensive wording when declining out-of-scope work. |
