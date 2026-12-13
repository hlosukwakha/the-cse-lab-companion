# Lab 7 Answer Key & Rubric: Hybrid Cloud Networking, Flow Logs, BGP, and Cost Traps

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 7, §7.8, *Hybrid routing and flow logs*, page 94.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Trace routes in both directions. The stale /28 for 10.40.10.16/28 wins over /24 for 10.40.10.20; after approved removal the /24 transit route wins. Compare actual reverse paths and BGP attributes.
2. ACCEPT means accepted at the recorded interface, not application success. REJECT shows a rejected flow at that point. Missing records can reflect logging gaps; check tunnel counters, both BGP route tables and firewall/return-path observations.
3. Peering is generally non-transitive; check specific provider gateway-transit rules. Overlapping CIDRs require renumbering or explicitly designed translation, not simply attaching a transit hub.
4. Identify S3 traffic via NAT metrics, routes and billed usage; a same-region S3 gateway endpoint where supported can avoid NAT processing. Verify endpoint policy and route scope before approved rollout.

**Local verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed.

## Extended lab solutions

- **Chapter:** Chapter 7: Cloud Networking and Hybrid Connectivity

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic RFC 1918 / RFC 5398 data)


---

## Part 1: Worked Solutions: Flow Log & Asymmetric BGP/VPN Triage (Artefact 1)

### 1. Decoding the AWS VPC Flow Log

- **Fields decoded:** Version `2`, account `111122223333`, interface `eni-0a1b2c`, source `10.140.2.15:51822` → destination `10.40.10.20:5432`, IP protocol `6` (TCP), `3` packets (`3 × 60 = 180` bytes: initial `SYN` + retransmissions), action **`ACCEPT`**, log status `OK` [[146](../../REFERENCES.md#reference-146)].
- **What this proves & rules out:** Outbound `SYN` packets passed `10.140.2.15`'s outbound Security Group and subnet NACL cleanly; **supporting acceptance at the observed client ENI, not ruling out all path or firewall failures** [[146](../../REFERENCES.md#reference-146)]. No return flow record was observed; check capture scope, aggregation and skipped records before concluding no `SYN-ACK` arrived at `eni-0a1b2c`.

### 2. Asymmetric BGP Routing Root Cause & Fix

- **Root cause:** Both `vpn-tun-01` and `vpn-tun-02` advertise `10.40.10.0/24` with identical `AS_PATH` (`64496`) and `MED` (`100`) across documentation ASNs `64496` ↔ `64497` (`RFC 5398`) [[141](../../REFERENCES.md#reference-141), [142](../../REFERENCES.md#reference-142)]. AWS sent outbound `SYN` packets down `vpn-tun-01`, while `dc-ams-01` routed return `SYN-ACK` packets out `vpn-tun-02`, causing `dc-ams-01`'s stateful firewall to drop the return traffic as out-of-state [[141](../../REFERENCES.md#reference-141)].
- **Fix:** Apply **BGP `AS_PATH` prepending** (for example, `64496 64496`) and/or a **higher `MED`** on `vpn-tun-02` (preferring `vpn-tun-01` cleanly in both directions during normal operation while retaining automatic failover to `vpn-tun-02` if Tunnel 1 fails) [[141](../../REFERENCES.md#reference-141)].

### 3. IKEv2 Phases & VPN Tunnel MTU

- **Two IKEv2 phases (`RFC 7296`):** (1) **IKE SA** (Phase 1 authenticating peers and establishing the control channel) and (2) **Child SA** (Phase 2 encrypting data-plane ESP payloads) [[139](../../REFERENCES.md#reference-139)].
- **Why TCP MSS clamping is required:** IPsec encapsulation adds outer headers that shrink effective tunnel MTU to `~1400` bytes on AWS Site-to-Site VPN; clamping TCP MSS prevents silent Path MTU blackholes on large payloads [[140](../../REFERENCES.md#reference-140)].

---

## Part 2: Worked Solutions: Route Precedence, Peering & Transit Scaling (Artefact 2)

### 1. AWS Longest-Prefix Match (`rtb-prod-sub-a`)

- **Winning route for `10.40.10.20`:** **`10.40.10.16/28 -> eni-obsolete-nva`** wins because `/28` is a longer (more specific) prefix than `/24`, `/16`, and `/0` (`10.40.10.20` sits inside `10.40.10.16`–`10.40.10.31`) [[128](../../REFERENCES.md#reference-128)]. Because `eni-obsolete-nva` is decommissioned, that stale `/28` blackholes traffic!
- **Next winner after removing `/28`:** **`10.40.10.0/24 -> tgw-prod-eu`** (`/24` beats `/16` and `/0`, and static routes also outrank propagated BGP routes on equal prefix) [[128](../../REFERENCES.md#reference-128)].

### 2. Azure Equal-Prefix Precedence & Google Cloud Dynamic Routing Mode

- **Azure VNet winner for `10.40.10.0/24`:** **`User-Defined Route (UDR) -> VirtualAppliance (10.150.1.4)`** wins, because on equal prefix length Azure evaluates **`UDR > BGP > System`** [[129](../../REFERENCES.md#reference-129)].
- **Google Cloud VPC global routing trap:** Leaving a global VPC's **dynamic routing mode** set to **Regional** prevents Cloud Router BGP routes learned in one Region from propagating to subnets in other Regions; switch to **Global dynamic routing mode** when cross-Region BGP reachability is needed [[130](../../REFERENCES.md#reference-130)].

### 3. Non-Transitive Peering, Managed Transit Hubs & Scaling Math

- **Why Reachability Analyzer returned `Not reachable`:** Cloud VPC/VNet peering is strictly **non-transitive**; peering `vpc-analytics-eu` to `vpc-prod-eu` (`pcx-0987`) does **not** allow `vpc-analytics-eu` to transit `vpc-prod-eu` into `tgw-prod-eu` or `dc-ams-01` [[135](../../REFERENCES.md#reference-135), [149](../../REFERENCES.md#reference-149)].
- **Managed transit hubs across clouds:**
  - **AWS:** **AWS Transit Gateway (TGW)** with dedicated TGW route tables [[138](../../REFERENCES.md#reference-138)].
  - **Microsoft Azure:** **Hub-and-Spoke with Gateway Transit** (`AllowGatewayTransit` + `UseRemoteGateways`) or **Azure Virtual WAN** [[136](../../REFERENCES.md#reference-136)].
  - **Google Cloud:** **Network Connectivity Center (NCC)** connecting VPC spokes, HA VPN, and Interconnect [[137](../../REFERENCES.md#reference-137)].
- **Full-mesh peering count vs. Transit Gateway attachments:**
  - For $N = 8$ VPCs: $\frac{8 \times 7}{2} = \mathbf{28\text{ peering connections}}$ vs. only **`8` Transit Gateway attachments**.
  - For $N = 12$ VPCs: $\frac{12 \times 11}{2} = \mathbf{66\text{ peering connections}}$ vs. only **`12` Transit Gateway attachments** [[135](../../REFERENCES.md#reference-135), [138](../../REFERENCES.md#reference-138)].

---

## Part 3: Worked Solutions: Overlapping CIDRs & Dedicated Circuits (Artefact 3)

### 1. Bridging Overlapping CIDRs (`10.40.0.0/16`)

- **Why peering fails:** Standard Layer 3 routing and VPC/VNet peering forbid overlapping CIDR blocks because routers cannot distinguish which side owns `10.40.10.20` [[135](../../REFERENCES.md#reference-135), [136](../../REFERENCES.md#reference-136)].
- **Unidirectional private service-exposure primitives (no overlapping routing needed):**
  - **AWS:** **AWS PrivateLink** (Interface VPC Endpoints) [[132](../../REFERENCES.md#reference-132)].
  - **Microsoft Azure:** **Azure Private Link** (Private Endpoints projecting a private IP into the consumer VNet, contrasted with Service Endpoints which keep the service's public IP) [[133](../../REFERENCES.md#reference-133)].
  - **Google Cloud:** **Private Service Connect (PSC)**, explicitly designed to bridge consumer and producer VPCs even across overlapping RFC 1918 CIDRs [[134](../../REFERENCES.md#reference-134)].

### 2. Multi-Cloud Dedicated Private Circuits (No False Equivalence)

- **AWS Direct Connect:** Supports **Private VIFs** (to a single VGW), **Transit VIFs** (to a Direct Connect Gateway + Transit Gateway for multi-VPC access), and **Public VIFs** (to AWS public services like S3) [[143](../../REFERENCES.md#reference-143)].
- **Microsoft Azure ExpressRoute:** Separates **Azure Private Peering** (private VNet IPs) from **Microsoft Peering** (Microsoft 365 and public PaaS endpoints) [[144](../../REFERENCES.md#reference-144)].
- **Google Cloud Interconnect & HA VPN:** Pairs **Dedicated or Partner Interconnect** VLAN attachments (managed via **Cloud Router** BGP) with **HA VPN** (`99.99%` SLA with dual interfaces) [[145](../../REFERENCES.md#reference-145)].

---

## Part 4: Worked Solutions: Flow Log Blind Spots, Path Analysers & NAT Cost Math (Artefact 4)

### 1. NAT Gateway S3 Cost-Avoidance Calculation

- **Monthly NAT Gateway data-processing cost on `40,000 GB` (illustrative `$0.045/GB`, Dec 2026):**
  $$40{,}000\text{ GB} \times \$0.045/\text{GB} = \mathbf{\$1{,}800.00/\text{month}}$$
- **Eliminating the cost:** Deploy a free **Amazon S3 Gateway VPC Endpoint** in `vpc-prod-eu`'s private subnet route tables; routing S3 traffic directly across the AWS private network with `$0` hourly and `$0` per-GB NAT processing fees [[132](../../REFERENCES.md#reference-132), [131](../../REFERENCES.md#reference-131)]. *(Also watch cross-AZ transfer and unintended internet egress fallback from private circuits [[131](../../REFERENCES.md#reference-131)].)*

### 2. Three Things VPC / VNet Flow Logs CANNOT Show

1. **Packet payloads (Layer 7 data):** Flow logs record only L3/L4 5-tuple metadata (`ACCEPT`/`REJECT`, packets, bytes); they never capture HTTP `503` response bodies, TLS alerts, or SQL queries [[146](../../REFERENCES.md#reference-146), [147](../../REFERENCES.md#reference-147), [148](../../REFERENCES.md#reference-148)].
2. **Explicitly excluded internal/control traffic:** AWS VPC Flow Logs exclude Amazon DNS (`10.140.0.2`), instance metadata (`169.254.169.254`), DHCP, and Windows licence activation traffic [[146](../../REFERENCES.md#reference-146)].
3. **Unsampled per-packet granularity:** Flow logs aggregate over capture windows (and may sample flows, notably in Google Cloud VPC Flow Logs), so microbursts or individual TCP flag sequences require packet capture/mirroring [[148](../../REFERENCES.md#reference-148)]. *(Note: Azure **VNet Flow Logs** replace legacy NSG Flow Logs [[147](../../REFERENCES.md#reference-147)].)*

### 3. Zero-SSH Managed Cloud Path Analysers

- **AWS:** **AWS VPC Reachability Analyzer** (automated static control-plane reasoning across route tables, SGs, NACLs, peering, and Transit Gateways) [[149](../../REFERENCES.md#reference-149)].
- **Microsoft Azure:** **Azure Network Watcher** (`Next Hop`, `IP Flow Verify`, `Connection Troubleshoot`) [[150](../../REFERENCES.md#reference-150)].
- **Google Cloud:** **Network Intelligence Center Connectivity Tests** (`REACHABLE` / `UNREACHABLE` / `AMBIGUOUS` trace across firewalls, routes, NCC, VPNs, and Interconnect) [[151](../../REFERENCES.md#reference-151)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Three Errors Caught in Artefact 5

1. **Violates non-transitive VPC peering:** Adding a static route in `vpc-analytics-eu` pointing `10.40.10.0/24` at `pcx-0987` cannot transit through `vpc-prod-eu` to Amsterdam; attach `vpc-analytics-eu` directly to `tgw-prod-eu` [[135](../../REFERENCES.md#reference-135), [138](../../REFERENCES.md#reference-138)].
2. **Impossible overlapping-CIDR peering:** Cloud providers prohibit direct VPC peering between overlapping `10.40.0.0/16` CIDRs; expose the customs API privately via AWS PrivateLink / Azure Private Link / Google Cloud PSC instead [[135](../../REFERENCES.md#reference-135), [132](../../REFERENCES.md#reference-132), [134](../../REFERENCES.md#reference-134)].
3. **False privacy & costly NAT anti-pattern:** Routing S3 through a NAT Gateway still targets public S3 endpoints while incurring `$0.045/GB` (`$1,800/mo` on `40 TB`) NAT processing fees; use a free **S3 Gateway Endpoint** instead [[132](../../REFERENCES.md#reference-132), [131](../../REFERENCES.md#reference-131)].

### 2. Model Customer Reply (`CASE-2026-1620`)

> *"Hi Northbridge team: we reviewed your VPC Flow Logs, BGP tunnel telemetry, and Reachability Analyzer results for `CASE-2026-1620` and isolated both faults cleanly. First, Flow Logs confirm outbound `SYN` traffic from `10.140.2.15` to `10.40.10.20:5432` leaves `vpc-prod-eu` (`ACCEPT OK`) while both IPsec/BGP tunnels (`ASN 64496 ↔ 64497`) are `UP`, but identical `AS_PATH`/`MED` values across `vpn-tun-01` and `vpn-tun-02` are causing asymmetric return traffic drops on your stateful `dc-ams-01` firewall; prepending `AS_PATH` (or raising `MED`) on `vpn-tun-02` so both directions prefer `vpn-tun-01` will restore connectivity while preserving failover. Second, `vpc-analytics-eu` (`10.142.0.0/16`) cannot transit `vpc-prod-eu` via `pcx-0987` because VPC peering is non-transitive; attaching `vpc-analytics-eu` directly to `tgw-prod-eu` with route propagation will enable hybrid access to `dc-ams-01`. Please let me know once the `vpn-tun-02` BGP preference is applied so we can verify live traffic together."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately distinguishes AWS/Azure/GCP VPC/VNet scopes, route precedence (`UDR > BGP > System`), non-transitive peering vs. transit hubs, and dedicated circuit VIF/peering models. | Assumes VPC peering is transitive or equates Azure Service Endpoints with Private Endpoints. |
| **2. Collect & Verify** | Decodes VPC Flow Log `ACCEPT OK` (`180` bytes = 3 `SYN`s), identifies all 3 Flow Log blind spots (payloads, DNS/IMDS exclusions, sampling), and names all 3 managed path analysers. | Expects HTTP `503` bodies or `169.254.169.254` calls inside AWS VPC Flow Logs. |
| **3. Discriminate & Isolate** | Identifies `/28` longest-prefix hijack (`eni-obsolete-nva`), diagnoses asymmetric BGP routing across `vpn-tun-01`/`02`, verifies `28`/`66` mesh peering counts, `$1,800/mo` NAT S3 savings, and PrivateLink/PSC for overlapping CIDRs. | Misses `/28` beating `/24`, blames outbound AWS Security Groups despite `ACCEPT OK`, or tries to peer overlapping CIDRs. |
| **4. Act, Escalate & Communicate** | Rejects all 3 AI errors (transitive peering route, overlapping peering, S3 via NAT Gateway) and drafts a clear, blame-free customer reply with concrete BGP + TGW fixes. | Recommends static peering transit routes or routing S3 through a NAT Gateway for "privacy." |
