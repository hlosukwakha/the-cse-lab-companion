# Lab 7: Hybrid Cloud Networking: Flow Logs, BGP Asymmetric Routing, Route Precedence, PrivateLink/PSC, and NAT Cost Traps

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 7, §7.8, *Hybrid routing and flow logs*, page 94 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 7: Cloud Networking and Hybrid Connectivity

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic VPC Flow Logs, route tables, and BGP/VPN telemetry; no cloud account required)
- **Prerequisites:** Read Chapter 7, especially §7.1–§7.6.
- **Synthetic Data Notice:** All environments (**Northbridge Freight Logistics** `dc-ams-01` `10.40.10.0/24` ASN `64496` ↔ `vpc-prod-eu` `10.140.0.0/16` ASN `64497`, `vpc-analytics-eu` `10.142.0.0/16`, acquired partner `10.40.0.0/16`), RFC 5398 documentation ASNs (`64496`, `64497`), RFC 1918 private prefixes, account IDs (`111122223333`), ticket identifiers (`CASE-2026-1620`), and telemetry logs are 100% synthetic.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Contrast AWS VPC, Microsoft Azure VNet, and Google Cloud VPC scoping and route-precedence rules without false cross-cloud equivalence.
2. **Collect and verify:** Read AWS VPC Flow Logs, Azure VNet Flow Logs / Network Watcher, Google Cloud Connectivity Tests, and IKEv2/BGP tunnel state outputs without host shell access; explicitly noting what Flow Logs cannot show.
3. **Discriminate and isolate:** Diagnose asymmetric BGP routing across dual IPsec VPN tunnels, longest-prefix route hijacking, non-transitive VPC peering failures, overlapping-CIDR merger blocks, and un-endpointed NAT Gateway S3 cost spikes.
4. **Act, escalate, and communicate:** Calculate peering mesh scaling (`N(N-1)/2`) and NAT processing savings, draft a collaborative customer reply, and catch a flawed AI peering/NAT recommendation.

---

## Synthetic Diagnostic Bundle (`CASE-2026-1620`, Northbridge Freight Logistics)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: AWS VPC Flow Log & Dual IPsec VPN / BGP Telemetry (`dc-ams-01` ↔ `vpc-prod-eu`)

At `06:40 UTC`, Northbridge enabled a second redundant IPsec VPN tunnel (`vpn-tun-02`) between Amsterdam data center `dc-ams-01` (`10.40.10.0/24`, ASN `64496`) and `vpc-prod-eu` (`10.140.0.0/16`, ASN `64497`). Immediately afterward, TCP connections from `10.140.2.15` to `10.40.10.20:5432` hang silently until timeout.

```text
# AWS VPC Flow Log (ENI eni-0a1b2c on 10.140.2.15, window 06:45–06:46 UTC)
2 111122223333 eni-0a1b2c 10.140.2.15 10.40.10.20 51822 5432 6 3 180 1765435500 1765435560 ACCEPT OK
# (Zero return flow record observed from 10.40.10.20:5432 -> 10.140.2.15:51822)
# (Zero records logged for queries to 169.254.169.254 or VPC DNS 10.140.0.2)

# Managed Site-to-Site VPN & BGP Summary (06:46 UTC)
Tunnel      IKEv2_State  BGP_State    Peer_ASN  Local_ASN  Prefix_Received  AS_PATH        MED  Tunnel_MTU
vpn-tun-01  UP           ESTABLISHED  64496     64497      10.40.10.0/24    64496          100  1400
vpn-tun-02  UP           ESTABLISHED  64496     64497      10.40.10.0/24    64496          100  1400

# On-premises stateful active/standby firewall (dc-ams-01) telemetry:
06:45:12Z DROP tcp src=10.40.10.20:5432 dst=10.140.2.15:51822 flags=SYN-ACK reason="no matching session on egress vpn-tun-02 (SYN arrived on vpn-tun-01)"
```

### Artefact 2: Route Tables, Longest-Prefix Match & Non-Transitive Peering (`vpc-analytics-eu`)

1. **AWS Route Table (`rtb-prod-sub-a`, `vpc-prod-eu`): target destination `10.40.10.20`:**

| Destination Prefix | Target | Source |
|---|---|---|
| `0.0.0.0/0` | `nat-01` | Static |
| `10.40.0.0/16` | `vgw-legacy` | Propagated (BGP) |
| `10.40.10.0/24` | `tgw-prod-eu` | Static |
| `10.40.10.16/28` | `eni-obsolete-nva` (decommissioned appliance) | Static |

2. **Azure VNet Effective Route Table Check (separate Northbridge EU Azure VNet): equal prefix `10.40.10.0/24`:**
   - System route: `10.40.10.0/24 -> VNetPeering`
   - BGP route (ExpressRoute Private Peering): `10.40.10.0/24 -> VirtualNetworkGateway`
   - User-Defined Route (UDR): `10.40.10.0/24 -> VirtualAppliance (10.150.1.4)`

3. **Non-Transitive Peering Topology (`CASE-2026-1620`):**
   - `vpc-analytics-eu` (`10.142.0.0/16`) is connected via VPC Peering (`pcx-0987`) to `vpc-prod-eu` (`10.140.0.0/16`).
   - `vpc-prod-eu` connects to `dc-ams-01` (`10.40.10.0/24`) through `tgw-prod-eu`.
   - AWS VPC Reachability Analyzer (`10.142.1.10 -> 10.40.10.20`) returns **`Not reachable`**.
   - Northbridge also plans to expand to **`8` VPCs** (and eventually **`12` VPCs**) requiring full any-to-any and hybrid connectivity.

### Artefact 3: Overlapping-CIDR Merger & Multi-Cloud Dedicated Circuits

Northbridge acquires a logistics partner whose corporate network uses **`10.40.0.0/16`**; directly overlapping `dc-ams-01`'s `10.40.10.0/24`. The partner only needs to call one internal customs REST API hosted inside Northbridge's cloud VPC, without exposing full network-to-network routing. Separately, Northbridge asks how dedicated private circuits differ across AWS Direct Connect, Azure ExpressRoute, and Google Cloud Interconnect.

### Artefact 4: Un-Endpointed NAT Gateway S3 Egress Spike & Flow Log Blind Spots

Northbridge's finance team opens an urgent billing ticket: `vpc-prod-eu` transferred **`40,000 GB` (`40 TB`)** of nightly archive files from private-subnet EC2 instances to Amazon S3 in the same Region during November, routing through a **NAT Gateway** (at an illustrative rate of `$0.045/GB` data processing, date-stamped December 2026). Meanwhile, an engineer asks why AWS VPC Flow Logs did not record HTTP `503` error payloads or queries to `169.254.169.254` and VPC DNS `10.140.0.2`.

### Artefact 5: Flawed AI Networking Recommendation (`CASE-2026-1620`)

> *"Fix `CASE-2026-1620` immediately: add a static route in `vpc-analytics-eu` for `10.40.10.0/24` pointing to `pcx-0987` so it transits through `vpc-prod-eu` to Amsterdam, peer the partner's overlapping `10.40.0.0/16` VPC directly to `vpc-prod-eu`, and route all Amazon S3 backups through your NAT Gateway so the data stays off the public internet."*

---

## Part 1: Flow Log & Asymmetric BGP/VPN Triage (Artefact 1)

1. **Read the VPC Flow Log line:** Decode all key fields (`10.140.2.15 -> 10.40.10.20:5432`, protocol `6`, `3` packets, `180` bytes, `ACCEPT OK`). What does `ACCEPT OK` prove; and what hypothesis does it immediately rule out?
2. **Asymmetric BGP diagnosis & fix:** Both `vpn-tun-01` and `vpn-tun-02` show IKEv2 `UP` and BGP `ESTABLISHED` (`ASN 64496 ↔ ASN 64497`), yet `dc-ams-01`'s firewall dropped return `SYN-ACK`. Explain *why* equal `AS_PATH` and `MED` (`100`) caused asymmetric routing, and name the exact BGP attribute adjustment on `vpn-tun-02` that restores symmetric active/backup routing.
3. **IKEv2 & tunnel MTU check:** Name the two IKEv2 Security Association phases (`RFC 7296`) and state why a `1400`-byte IPsec VPN tunnel requires TCP MSS clamping.

---

## Part 2: Route Precedence, Non-Transitive Peering & Transit Scaling Math (Artefact 2)

1. **AWS longest-prefix match:** In `rtb-prod-sub-a`, which exact route entry wins for destination `10.40.10.20`, and why does it break connectivity? Once that obsolete route is removed, which entry wins next?
2. **Azure equal-prefix precedence:** In the Azure VNet effective route table (all three routes matching `10.40.10.0/24`), which route wins under Azure's precedence rule (`UDR` vs. `BGP` vs. `System`)? What Google Cloud VPC dynamic routing mode setting would block Cloud Router BGP routes from reaching another Region inside the same global VPC?
3. **Non-transitive peering & mesh math:**
   - Explain why AWS VPC Reachability Analyzer returned `Not reachable` for `vpc-analytics-eu` (`10.142.1.10`) → `dc-ams-01` (`10.40.10.20`), and name the managed transit hub service on **AWS**, **Microsoft Azure**, and **Google Cloud**.
   - Calculate the exact number of peerings required for a full peering mesh of **`8` VPCs** and **`12` VPCs** using $N(N-1)/2$, compared with the number of Transit Gateway attachments needed.

---

## Part 3: Overlapping CIDRs & Multi-Cloud Dedicated Circuits (Artefact 3)

1. **Overlapping CIDR resolution:** Why can't Northbridge peer the partner's `10.40.0.0/16` network directly with `dc-ams-01`/`vpc-prod-eu`? Name the unidirectional private service-exposure primitive on **AWS**, **Microsoft Azure**, and **Google Cloud** that exposes the customs API cleanly across overlapping CIDRs.
2. **Dedicated private circuit comparison:** Match each hyperscaler's dedicated circuit to its private vs. public/transit peering constructs without false equivalence: **AWS Direct Connect** (Private / Transit / Public VIFs), **Azure ExpressRoute** (Private vs. Microsoft Peering), and **Google Cloud Interconnect + HA VPN**.

---

## Part 4: Flow Log Blind Spots, Path Analysers & NAT S3 Cost Math (Artefact 4)

1. **NAT Gateway S3 cost calculation:** At the illustrative `$0.045/GB` NAT Gateway data-processing rate, calculate Northbridge's monthly NAT processing charge on `40,000 GB` (`40 TB`) of S3 transfers. Which AWS VPC endpoint type eliminates that per-GB NAT processing fee completely?
2. **Flow Log blind spots:** List **three** things VPC Flow Logs (AWS, Azure VNet Flow Logs, GCP VPC Flow Logs) **cannot** show, explaining why `169.254.169.254`, VPC DNS `10.140.0.2`, and HTTP `503` payloads were absent.
3. **Managed path analysers:** Name the zero-SSH static/control-plane path analyser on **AWS**, **Microsoft Azure**, and **Google Cloud**.

---

## Part 5: Auditing the Flawed AI Networking Advice & Customer Reply (Artefact 5)

1. Identify all **three** technical or architectural errors inside Artefact 5's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free customer reply for `CASE-2026-1620` addressing both the BGP `vpn-tun-02` symmetry fix and the `vpc-analytics-eu` Transit Gateway attachment.

---

## Part 6: Self-Verification and Cleanup

1. Compare your answers, route-table evaluations, mesh/NAT calculations, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Because this is a `[SYNTHETIC-ARTIFACT]` `$0` offline exercise using synthetic RFC 1918 / RFC 5398 data, no cloud resources were created and no teardown is required.
