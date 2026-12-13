# Lab 5 Answer Key & Rubric: Hybrid DNS Forensics, DNSSEC, Split-Horizon, and TTL Math

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 5, §5.9, *Hybrid DNS forensics*, page 69.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. EDE 6 indicates DNSSEC bogus validation. Compare DS/DNSKEY/signatures and expiry at authoritative servers; investigate stale delegation or rollover and resolver clock before changing records.
2. A private zone can be authoritative for a matching suffix without falling back to public records. Add necessary records to the private zone or use a narrower delegated private namespace.
3. Negative TTL min(900, 900) = 900 s; 09:12 + 15 min = 09:27 UTC. Flushing a client cannot clear an upstream resolver's negative cache.
4. Compare dig against the actual resolver with OS-native resolution (getent or platform equivalent), VPN and hosts/search configuration. Use supported apex alias/address records and targeted TTL management, not an apex CNAME or blanket zero TTL.

**Local verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed.

## Extended lab solutions

- **Chapter:** Chapter 5: DNS, Domain Routing, and Name Resolution

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic RFC 6761 / RFC 5737 data)


---

## Part 1: Worked Solutions: DNSSEC `SERVFAIL` & Delegation (Artefact 1)

### 1. Structured Evidence Interpretation (`CASE-2026-1122`)

- **Direct observation:** Query 1A (`dig +dnssec`) returned `status: SERVFAIL` with RFC 8914 `EDE: 6 (DNSSEC Bogus): (no RRSIG covering portal.northbridge-freight.example/A)` [[103](../../REFERENCES.md#reference-103), [104](../../REFERENCES.md#reference-104)]; Query 1B (`dig +cd`) returned `status: NOERROR` with `198.51.100.44` (`TTL 300`); Query 1C showed the parent TLD still publishes an active `DS` record (`51924`) [[101](../../REFERENCES.md#reference-101)].
- **Confirmed fact:** The new authoritative nameserver is reachable and serving valid `A` data, but the DNSSEC chain of trust is broken because the parent zone promises a signed child zone (`DS` present) while the child zone is unsigned (no matching `RRSIG`/`DNSKEY`) [[102](../../REFERENCES.md#reference-102), [101](../../REFERENCES.md#reference-101)].
- **Negative evidence:** `dig +cd` succeeding immediately rules out an unreachable authoritative nameserver, broken L3/L4 port `53` connectivity, or missing `A` record [[101](../../REFERENCES.md#reference-101), [104](../../REFERENCES.md#reference-104)].

### 2. Registrar Fix & In-Bailiwick Glue Records

- **Fix:** Remove the stale `DS` record at the domain registrar (or pre-publish the new provider's DNSSEC `DNSKEY`/`DS` records cleanly during a coordinated rollover before switching `NS` delegation) [[101](../../REFERENCES.md#reference-101), [102](../../REFERENCES.md#reference-102)].
- **Why glue records matter:** When a domain delegates to nameservers inside its own domain (such as `ns1.northbridge-freight.example`), recursive resolvers cannot look up `ns1`'s IP without first reaching `ns1`. Parent-zone **glue records** (`A`/`AAAA` records returned in the Additional section of the referral) break that circular dependency; stale or missing glue causes lame delegations [[90](../../REFERENCES.md#reference-90), [96](../../REFERENCES.md#reference-96), [92](../../REFERENCES.md#reference-92)].

### 3. DNSSEC Security Scope

DNSSEC guarantees **origin authenticity and data integrity** via cryptographic signatures; it does **not** encrypt DNS queries or responses in transit [[102](../../REFERENCES.md#reference-102)].

---

## Part 2: Worked Solutions: Split-Horizon Shadowing & TTL Math (Artefact 2)

### 1. Split-Horizon Shadowing Root Cause & Fixes

- **Root cause:** Associating a Route 53 Private Hosted Zone for the apex `northbridge-freight.example` with `vpc-prod-eu` makes the VPC resolver (`10.140.0.2`) treat that private zone as **authoritative** for the entire `northbridge-freight.example` namespace inside the VPC; it does **not** fall back to public DNS when `docs.northbridge-freight.example` is absent from the private zone, so it returns `NXDOMAIN` with the private `SOA` [[85](../../REFERENCES.md#reference-85), [92](../../REFERENCES.md#reference-92)].
- **Two clean fixes:**
  1. **Preferred architectural fix:** Delete the apex PHZ and scope private records under a dedicated subdomain zone (for example, `internal.northbridge-freight.example`), leaving public records (`docs`, `portal`) untouched.
  2. **Apex split-horizon fix:** If the apex PHZ is required, explicitly populate and maintain every needed public record (`docs.northbridge-freight.example -> 203.0.113.80`) inside the private zone.

### 2. Multi-Cloud Private DNS Comparison (No False Equivalence)

| Cloud Provider | Built-In VPC/VNet Resolver IP | Private Zone & Hybrid Forwarding Bridge |
|---|---|---|
| **AWS** [[85](../../REFERENCES.md#reference-85), [88](../../REFERENCES.md#reference-88)] | VPC CIDR `+2` (and `169.254.169.253`; requires `enableDnsSupport` / `enableDnsHostnames`) | **Route 53 Private Hosted Zones** + **Route 53 Resolver Inbound/Outbound Endpoints** & Conditional Forwarding Rules |
| **Microsoft Azure** [[86](../../REFERENCES.md#reference-86), [89](../../REFERENCES.md#reference-89)] | **`168.63.129.16`** | **Azure Private DNS Zones** (linked via VNet Links) + **Azure DNS Private Resolver** (inbound/outbound subnets & Forwarding Rulesets) |
| **Google Cloud** [[87](../../REFERENCES.md#reference-87)] | Metadata server **`169.254.169.254`** routing to Cloud DNS | **Cloud DNS Private Zones** / Forwarding / Peering Zones + **Inbound Server Policy** & Outbound Forwarding Zones |

### 3. Exact TTL & RFC 2308 Negative-Caching Calculations

- **Artefact 2 (`09:12:00 UTC`, `SOA RR TTL = 900s`, `SOA MINIMUM = 900s`):**
  $$\text{Negative TTL} = \min(900,\; 900) = \mathbf{900\text{ seconds (15 minutes)}}$$
  Cached `NXDOMAIN` expires at **`09:27:00 UTC`** [[100](../../REFERENCES.md#reference-100)].
- **Zone X (`SOA RR TTL = 3600s`, `SOA MINIMUM = 300s`):**
  $$\min(3600,\; 300) = \mathbf{300\text{ seconds (5 minutes)}}\quad\text{(NOT 3600s!)}$$
- **Zone Y (`SOA RR TTL = 180s`, `SOA MINIMUM = 1800s`):**
  $$\min(180,\; 1800) = \mathbf{180\text{ seconds (3 minutes)}}\quad\text{(NOT 1800s!)}$$ [[100](../../REFERENCES.md#reference-100)]
- **Positive cutover stale window (`86400s` old TTL cached `3600s` earlier):**
  $$86{,}400 - 3{,}600 = \mathbf{82{,}800\text{ seconds (23 hours)}}$$
  Lowering a TTL to `60s` ten minutes before cutover does not shrink timers already cached in recursive resolvers; always lower TTLs at least `1×` the old TTL ahead of migration [[91](../../REFERENCES.md#reference-91), [97](../../REFERENCES.md#reference-97)].

---

## Part 3: Worked Solutions: Zone Apex `CNAME`, `MX`/`SRV`, `CAA` & RCODEs (Artefact 3)

### 1. Four Errors in Kestrel Workbooks' Zone Snippet

1. **Illegal `CNAME` at zone apex (`kestrel-saas.example`):** Under RFC 1034 and RFC 2181, a `CNAME` cannot coexist with any other record type (`SOA`, `NS`, `MX`, `CAA`) at the same owner name [[90](../../REFERENCES.md#reference-90), [97](../../REFERENCES.md#reference-97)].
2. **`MX` pointing to a `CNAME` (`mail-cname.kestrel-saas.example`):** RFC 1912 prohibits `MX` targets from pointing to a `CNAME` (must point directly to a hostname with `A`/`AAAA` records) [[96](../../REFERENCES.md#reference-96)].
3. **`SRV` pointing to a `CNAME` (`sip-cname.kestrel-saas.example`):** RFC 2782 requires `SRV` target names to point to a host with address records, not an alias (`CNAME`) [[98](../../REFERENCES.md#reference-98)].
4. **Restrictive parent `CAA` blocking subdomain issuance:** `kestrel-saas.example. IN CAA 0 issue "digicert.example"` is inherited down the tree by `app.kestrel-saas.example` (RFC 8659), forbidding `letsencrypt.example` from issuing certificates until `0 issue "letsencrypt.example"` is added at the apex or on `app.kestrel-saas.example` [[99](../../REFERENCES.md#reference-99)]. *(Note: `.example` names are strictly RFC 6761 documentation domains [[93](../../REFERENCES.md#reference-93)].)*

### 2. How `ALIAS` / `ANAME` / Route 53 Alias Solves the Apex Problem

Provider-specific extensions such as **AWS Route 53 Alias** records evaluate target cloud endpoints internally at the authoritative server and return standard **`A` / `AAAA`** records on the wire to resolvers; satisfying RFC 1034 / RFC 2181 coexistence rules at the zone apex (while remaining provider-specific configurations rather than an IETF wire record type) [[88](../../REFERENCES.md#reference-88), [91](../../REFERENCES.md#reference-91)].

### 3. `NXDOMAIN` vs. `NODATA` vs. `REFUSED`

- **`NXDOMAIN` (`RCODE 3`):** The queried domain name does not exist at all in the authoritative zone (negatively cached per RFC 2308) [[100](../../REFERENCES.md#reference-100), [92](../../REFERENCES.md#reference-92)].
- **`NODATA` (`RCODE 0` / `NOERROR`, `ANSWER: 0`):** The domain name *does* exist, but has no records of the requested `qtype` (e.g., `AAAA` missing while `A` exists; also negatively cached per RFC 2308) [[100](../../REFERENCES.md#reference-100)].
- **`REFUSED` (`RCODE 5`):** Policy refusal; commonly querying an authoritative server that does not host the zone (lame delegation) or querying a closed recursive resolver from an unauthorised source IP [[91](../../REFERENCES.md#reference-91)].

---

## Part 4: Worked Solutions: Client Resolver Overrides & Cross-Platform Tooling (Artefact 4)

### 1. Why `dig` Returned `198.51.100.44` While `curl` Connected to `192.0.2.55`

`dig` queries DNS servers directly over port `53` and **bypasses the OS Name Service Switch (`/etc/nsswitch.conf`) and `/etc/hosts`** [[104](../../REFERENCES.md#reference-104), [94](../../REFERENCES.md#reference-94)]. Because `/etc/nsswitch.conf` specifies `hosts: files dns`, glibc applications (`curl`, `getent ahosts`) consult `/etc/hosts` *first* and match the stale static override `192.0.2.55 portal.northbridge-freight.example` before ever querying DNS [[94](../../REFERENCES.md#reference-94)]. Fix: remove the stale `/etc/hosts` line and verify with `getent ahosts portal.northbridge-freight.example`.

### 2. Meaning of `~internal.northbridge-freight.example` in `resolvectl`

In `systemd-resolved`, a leading tilde (`~`) marks a **routing-only domain** (split-DNS routing domain, *not* a search suffix): `systemd-resolved` routes queries ending in `internal.northbridge-freight.example` exclusively to `eth0`'s DNS server (`10.140.0.2`) without automatically appending that suffix to single-label hostnames [[95](../../REFERENCES.md#reference-95)].

### 3. Native Windows PowerShell Command

```powershell
Resolve-DnsName -Name portal.northbridge-freight.example -Type A -Server 198.51.100.53 -DnsOnly
```
*(Bypasses the local Windows DNS client cache and `hosts` file to query `198.51.100.53` directly over DNS [[105](../../REFERENCES.md#reference-105)].)*

---

## Part 5: Worked Solutions: Auditing the Flawed AI Fix & Customer Reply (Artefact 5)

### 1. Three Errors Caught in Artefact 5

1. **Illegal apex `CNAME`:** Creating a `CNAME` at `northbridge-freight.example` violates RFC 1034 / RFC 2181 coexistence rules with `SOA` and `NS` (use a Route 53 `Alias` record instead) [[90](../../REFERENCES.md#reference-90), [97](../../REFERENCES.md#reference-97), [88](../../REFERENCES.md#reference-88)].
2. **Misses the DNSSEC root cause:** Running `ipconfig /flushdns` on partner workstations cannot bypass `SERVFAIL` (`EDE 6`) returned by upstream validating resolvers due to the stale registrar `DS` record [[101](../../REFERENCES.md#reference-101), [103](../../REFERENCES.md#reference-103)].
3. **Permanent `TTL=0` hazard:** Disabling caching globally increases DNS query latency and billing volume while removing cache resilience if authoritative servers experience brief blips [[97](../../REFERENCES.md#reference-97)].

### 2. Model Customer Reply (`CASE-2026-1122`)

> *"Hi Northbridge team: we isolated two separate DNS causes behind `CASE-2026-1122`. First, external `SERVFAIL` errors stem from a DNSSEC chain mismatch (`EDE 6: DNSSEC Bogus`): the parent zone still holds the `DS` record from your previous DNS provider while the new authoritative zone is unsigned (`dig +cd` resolves `198.51.100.44` cleanly); updating or removing that stale `DS` record at your registrar will restore external resolution as parent caches expire. Second, internal `NXDOMAIN` errors on `docs.northbridge-freight.example` occur because the new Route 53 Private Hosted Zone at the apex `northbridge-freight.example` overrides public lookups inside `vpc-prod-eu`; moving internal records to a scoped subdomain zone (such as `internal.northbridge-freight.example`) or adding `docs` (`203.0.113.80`) to the private zone resolves this, noting that existing negative caches may take up to `900` seconds (`15` minutes) to clear. Please let me know once both changes are applied so we can verify resolution together."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately distinguishes authoritative vs. recursive vs. OS stub layers, explains glue records, and compares AWS/Azure/GCP private DNS without false equivalence. | Treats Route 53 Private Hosted Zones as falling back to public DNS or conflates `ALIAS` with an IETF wire record type. |
| **2. Collect & Verify** | Reads `dig +dnssec` (`EDE 6`), `dig +cd`, `getent ahosts`, `resolvectl` (`~` routing domain), and writes valid `Resolve-DnsName -DnsOnly` commands. | Trusts `dig` alone while missing `/etc/hosts` override or misinterprets `~` as a search suffix. |
| **3. Discriminate & Isolate** | Verifies exact negative-cache math (`900s` -> `09:27:00 UTC`; Zone X `300s`; Zone Y `180s`) and positive stale window (`82,800s` / `23h`), catches all 4 zone-file errors (`CNAME` apex, `MX`/`SRV` to `CNAME`, `CAA` inheritance), and separates `NXDOMAIN`/`NODATA`/`REFUSED`. | Picks `max()` instead of `min()` for RFC 2308 negative caching or overlooks `CAA` inheritance. |
| **4. Act, Escalate & Communicate** | Rejects all 3 AI errors (`CNAME` apex, `TTL=0`, `ipconfig /flushdns`) and writes a calm, blame-free customer reply setting accurate `900s` cache-expiry expectations. | Follows the AI's `TTL=0` / `flushdns` advice or blames the customer's migration team. |
