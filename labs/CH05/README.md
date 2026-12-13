# Lab 5: Hybrid DNS Forensics: DNSSEC `SERVFAIL`, Split-Horizon Shadowing, `CNAME`/`CAA` Traps, and Resolver Overrides

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 5, §5.9, *Hybrid DNS forensics*, page 69 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 5: DNS, Domain Routing, and Name Resolution

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic DNS traces and zone exports; no cloud account or live domain required)
- **Prerequisites:** Read Chapter 5, especially §5.2–§5.7.
- **Synthetic Data Notice:** All domains (`northbridge-freight.example`, `portal.northbridge-freight.example`, `docs.northbridge-freight.example`, `app.kestrel-saas.example`, RFC 6761), IPv4 addresses (`198.51.100.44`, `203.0.113.80`, `192.0.2.55`, RFC 5737), private VPC ranges (`10.140.0.0/16`), ticket identifiers (`CASE-2026-1122`), and CLI outputs are 100% synthetic.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Trace DNS delegation, parent/child `NS`/`DS`/glue alignment, and public versus private split-horizon zones across AWS Route 53, Microsoft Azure Private DNS, and Google Cloud DNS.
2. **Collect and verify:** Interpret remote `dig`, `drill`, `getent ahosts`, `resolvectl`, and Windows PowerShell `Resolve-DnsName` outputs accurately; distinguishing cached recursive answers, authoritative zone data, and OS stub-resolver overrides without requiring host shell access for public checks.
3. **Discriminate and isolate:** Separate DNSSEC validation failures (`SERVFAIL` + `EDE 6`), incomplete private-zone apex shadowing (`NXDOMAIN` + RFC 2308 negative caching), `CNAME` apex violations, restrictive `CAA` blocks, and stale `/etc/hosts` entries.
4. **Act, escalate, and communicate:** Calculate exact positive and negative cache expiry windows, draft a clear registrar/customer remediation message, and catch a flawed AI-generated DNS fix.

---

## Synthetic Diagnostic Bundle (`CASE-2026-1122`)

Inspect all five synthetic artefacts below before answering Parts 1–5. Complete every exercise before checking [worked solutions](answers.md).

### Artefact 1: External DNSSEC `SERVFAIL` (`portal.northbridge-freight.example`)

At `08:00 UTC`, **Northbridge Freight Logistics** migrated its public authoritative DNS for `northbridge-freight.example` to a new cloud DNS provider. At `09:10 UTC`, external European partners report `SERVFAIL`:

```text
# Query 1A — Standard validating recursive resolver (09:11 UTC)
$ dig +dnssec portal.northbridge-freight.example A
;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL, id: 44102
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags: do; udp: 1232
; EDE: 6 (DNSSEC Bogus): (no RRSIG covering portal.northbridge-freight.example/A)

# Query 1B — Same recursive resolver with Checking Disabled (+cd)
$ dig +cd +noall +answer +comments portal.northbridge-freight.example A
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 44109
;; flags: qr rd ra cd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
portal.northbridge-freight.example. 300 IN A 198.51.100.44

# Query 1C — Parent TLD referral check for DS records
$ dig +noall +answer @a.gtld-servers.example northbridge-freight.example DS
northbridge-freight.example. 86400 IN DS 51924 13 2 9F86D081884C7D659A2FEAA0C55AD015A3BF4F1B2B0B822CD15D6C15B0F00A08
```

### Artefact 2: Split-Horizon Route 53 Private Hosted Zone Shadowing & Negative Caching

Inside AWS `vpc-prod-eu` (`10.140.0.0/16`, resolver `10.140.0.2`), an engineer created a Route 53 Private Hosted Zone at the apex **`northbridge-freight.example`** containing only `db.northbridge-freight.example -> 10.140.3.10`. At `09:12:00 UTC`, a worker VM queries the public documentation site `docs.northbridge-freight.example`:

```text
# Inside vpc-prod-eu (09:12:00 UTC)
$ dig +noall +comments +authority docs.northbridge-freight.example A
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 22014
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
;; AUTHORITY SECTION:
northbridge-freight.example. 900 IN SOA ns-1024.awsdns-00.example. awsdns-hostmaster.example. 1 7200 900 1209600 900

# External public recursive resolver (09:12:05 UTC)
$ dig +noall +answer +comments @192.0.2.53 docs.northbridge-freight.example A
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 22019
docs.northbridge-freight.example. 300 IN A 203.0.113.80
```

*(Also evaluate two additional negative-cache SOA pairs in Part 2: **Zone X** with `SOA RR TTL = 3600s` and `SOA MINIMUM = 300s`, and **Zone Y** with `SOA RR TTL = 180s` and `SOA MINIMUM = 1800s`, plus a positive cutover where a `86400s` TTL was lowered to `60s` ten minutes before cutover while an ISP resolver cached the old IP `3600s` earlier.)*

### Artefact 3: Kestrel Workbooks Zone Apex `CNAME` Error & `CAA` Certificate Renewal Block

**Kestrel Workbooks** (`kestrel-saas.example`) attempts two zone updates on `app.kestrel-saas.example` and the apex `kestrel-saas.example`:

```text
# Draft zone file snippet rejected by authoritative DNS validator:
kestrel-saas.example.       3600 IN SOA   ns1.kestrel-saas.example. hostmaster.kestrel-saas.example. 2026121101 7200 900 1209600 300
kestrel-saas.example.       3600 IN NS    ns1.kestrel-saas.example.
kestrel-saas.example.       300  IN CNAME kestrel-alb-eu.elb.example.
kestrel-saas.example.       300  IN MX    10 mail-cname.kestrel-saas.example.
mail-cname.kestrel-saas.example. 300 IN CNAME mx1.mail-provider.example.
kestrel-saas.example.       300  IN CAA   0 issue "digicert.example"
_sip._tls.kestrel-saas.example.  300 IN SRV 10 60 5061 sip-cname.kestrel-saas.example.
```

Automated TLS certificate renewal for `app.kestrel-saas.example` via `letsencrypt.example` suddenly fails with *"CAA record forbids issuance."*

### Artefact 4: Linux & Windows Client Resolver Discrepancy (`dig` vs. `curl` / `getent` / `resolvectl` / `Resolve-DnsName`)

On a Linux application VM in `vpc-prod-eu`, `dig` returns the new load-balancer IP `198.51.100.44`, yet `curl https://portal.northbridge-freight.example` keeps connecting to the decommissioned IP `192.0.2.55`:

```text
$ dig +short portal.northbridge-freight.example A
198.51.100.44

$ getent ahosts portal.northbridge-freight.example
192.0.2.55      STREAM portal.northbridge-freight.example

$ grep '^hosts:' /etc/nsswitch.conf
hosts:          files dns

$ grep northbridge /etc/hosts
192.0.2.55  portal.northbridge-freight.example

$ resolvectl status eth0 | head -n 5
Link 2 (eth0)
    Current Scopes: DNS
         Protocols: +DefaultRoute -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
Current DNS Server: 10.140.0.2
       DNS Domains: ~internal.northbridge-freight.example
```

Separately, a Windows operator asks for the native PowerShell command to query `portal.northbridge-freight.example` directly against DNS server `198.51.100.53` bypassing the local Windows cache.

### Artefact 5: Flawed AI DNS Remediation (`CASE-2026-1122`)

> *"Fix `CASE-2026-1122` right now: create a `CNAME` record at the apex `northbridge-freight.example` pointing to your ALB DNS name, set all zone TTLs to `0` seconds permanently so changes propagate instantly, and ask your European partners to run `ipconfig /flushdns` to clear the `SERVFAIL`."*

---

## Part 1: Diagnosing DNSSEC `SERVFAIL` & Delegation (Artefact 1)

1. **Evidence interpretation:** From Queries 1A–1C, state the **direct observation**, **confirmed fact**, **negative evidence** (what `dig +cd` rules out), and exact **root cause** of the `SERVFAIL` errors.
2. **Registrar & glue check:** What must Northbridge update at their domain registrar to resolve `CASE-2026-1122`, and why do **glue records** matter whenever a domain delegates to in-bailiwick nameservers (such as `ns1.northbridge-freight.example`)?
3. **DNSSEC scope check:** Does DNSSEC encrypt DNS queries in transit, or does it guarantee origin authenticity and data integrity?

---

## Part 2: Split-Horizon Shadowing & Positive/Negative TTL Math (Artefact 2)

1. **Split-horizon root cause:** Why did `docs.northbridge-freight.example` suddenly return `NXDOMAIN` inside `vpc-prod-eu` while resolving cleanly to `203.0.113.80` on public resolvers? Give **two** clean architectural fixes (one scoping the private zone to a subdomain, one retaining the apex zone).
2. **Multi-cloud private DNS check:** State the built-in VPC/VNet resolver IP and hybrid on-premises forwarding bridge on **AWS**, **Microsoft Azure**, and **Google Cloud** without false equivalence.
3. **Exact TTL & RFC 2308 negative-caching calculations:**
   - For Artefact 2 (`09:12:00 UTC`, `SOA RR TTL = 900s`, `SOA MINIMUM = 900s`), what is the maximum negative-cache duration in minutes, and at what exact **UTC timestamp** does that cached `NXDOMAIN` expire?
   - Calculate the RFC 2308 negative-cache TTL for **Zone X** (`SOA RR TTL = 3600s`, `SOA MINIMUM = 300s`) and **Zone Y** (`SOA RR TTL = 180s`, `SOA MINIMUM = 1800s`).
   - For the positive cutover (`86400s` old TTL lowered to `60s` 10 minutes before cutover), how many **seconds** (and **hours**) can an ISP resolver that cached the record `3600s` earlier keep serving the stale IP?

---

## Part 3: Zone Apex `CNAME`, `MX`/`SRV` Targets, and `CAA` Blocks (Artefact 3)

1. Identify all **four** RFC or operational errors inside Kestrel Workbooks' Artefact 3 zone snippet (`CNAME` at apex, `MX` target, `SRV` target, and `CAA` inheritance blocking `app.kestrel-saas.example`).
2. Explain how provider-specific **`ALIAS` / `ANAME`** records (such as AWS Route 53 **Alias** records) solve apex routing without violating RFC 1034 / RFC 2181, and note what resolvers actually receive on the wire.
3. Explain the difference between **`NXDOMAIN`** (`RCODE 3`), **`NODATA`** (`RCODE 0` with `0` answers), and **`REFUSED`** (`RCODE 5`).

---

## Part 4: Client Resolver Overrides & Cross-Platform Tooling (Artefact 4)

1. **Why `dig` disagreed with `curl`:** Using Artefact 4, explain why `dig` returned `198.51.100.44` while `curl` connected to `192.0.2.55`, referencing `/etc/nsswitch.conf`, `/etc/hosts`, and `getent ahosts`.
2. **`systemd-resolved` routing domain:** What does `~internal.northbridge-freight.example` in `resolvectl status eth0` tell you about how `systemd-resolved` routes queries for `internal.northbridge-freight.example` versus public domains?
3. **Windows PowerShell command:** Write the exact `Resolve-DnsName` command (with server and cache-bypass switch) to query `portal.northbridge-freight.example` (`A`) directly against `198.51.100.53`.

---

## Part 5: Auditing the Flawed AI DNS Fix & Customer Communication (Artefact 5)

1. Identify all **three** technical errors in Artefact 5's AI-generated recommendation.
2. Draft a concise (4–5 sentence) customer reply for `CASE-2026-1122` explaining both the external DNSSEC `DS` fix and the internal Route 53 Private Hosted Zone fix clearly, including the `900`-second negative-cache expectation and zero blame.

---

## Part 6: Self-Verification and Cleanup

1. Compare your answers, TTL calculations, PowerShell command, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Because this is a `[SYNTHETIC-ARTIFACT]` `$0` offline exercise using RFC 6761 / RFC 5737 data, no live zones or local services were altered and no teardown is required.
