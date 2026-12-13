# Lab 4 Answer Key & Rubric: Hybrid Network Triage, PMTUD Blackholes, and SNAT Exhaustion

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 4, §4.9, *Hybrid network triage*, page 55.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Immediate RST suggests an active refusal or reset; repeated SYNs/silent timeout suggests drop or path failure. Correlate socket listeners, both-direction packet evidence, route and firewall logs.
2. At MTU 1,400: ICMP payload 1,372 bytes; base IPv4 TCP MSS 1,360 bytes; with 12 bytes TCP options, data payload 1,348 bytes. Assumes no IP options.
3. 65% loss only at the intermediate hop with 0% at destination can reflect rate-limited ICMP responses, not forwarding loss. Corroborate end-to-end loss and latency.
4. Demand 60,000 versus ceiling 55,000: shortfall 5,000 connections. Reuse/pool connections and bound concurrency; add suitable capacity or destination-aware routing/endpoints after reviewing quotas and metrics.

**Local verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed. The optional privileged network namespace track has not been executed.

## Extended lab solutions

- **Chapter:** Chapter 4: Networking Fundamentals for Remote Support

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; optional Part 5 Linux `ip netns` script tagged `[NOT-YET-TESTED]`)


---

## Part 1: Worked Solutions: TCP & Firewall Signatures (Artefact 1)

### 1. Capture 1A: Immediate TCP `RST` (`Connection Refused`)

- **Why `[R.]` arrived in `0.48 ms`:** The `SYN` reached `10.140.3.10` cleanly; proving basic Internet-layer (`RFC 791` / `RFC 1122`) CIDR routing (`10.140.2.0/24` → `10.140.3.10` inside `10.140.0.0/16`) works [[61](../../REFERENCES.md#reference-61), [62](../../REFERENCES.md#reference-62), [64](../../REFERENCES.md#reference-64), [65](../../REFERENCES.md#reference-65)]. The kernel on `10.140.3.10` actively replied with TCP Reset (`RST`) because no socket is listening on `10.140.3.10:5432` [[69](../../REFERENCES.md#reference-69)].
- **Exact `ss` proof:** `tcp LISTEN 0 128 127.0.0.1:5432` shows PostgreSQL is bound strictly to loopback (`127.0.0.1`) rather than `0.0.0.0` or `10.140.3.10` [[70](../../REFERENCES.md#reference-70)]. Fix: update `listen_addresses` in PostgreSQL configuration (keeping least-privilege Security Group scoping to port `5432`, an IANA Registered Port [[68](../../REFERENCES.md#reference-68)]).

### 2. Capture 1B: Stateless AWS NACL Missing Ephemeral Return Ports

- **Root cause:** The server received `SYN` on port `443` (allowed by Inbound Rule `100`) and transmitted `SYN-ACK` back to client ephemeral port **`51420`** (in the IANA Dynamic/Ephemeral range `49152`–`65535`, with Linux often starting at `32768` [[68](../../REFERENCES.md#reference-68)]). Because AWS Network ACLs are **stateless**, Outbound Rule `100` (which allowed only destination port `443`) did **not** match destination port `51420`, so Default Rule `*` silently dropped the `SYN-ACK` [[56](../../REFERENCES.md#reference-56)]. The client remained in `SYN-SENT` and retransmitted `SYN` using RFC 6298 exponential RTO backoff (`+1s`, `+2s` → `t+3s`) [[69](../../REFERENCES.md#reference-69), [71](../../REFERENCES.md#reference-71)].
- **Fix:** Add an explicit Outbound NACL Allow rule for TCP ephemeral return ports (`1024`–`65535` or `32768`–`65535`) to `10.140.2.0/24` [[56](../../REFERENCES.md#reference-56)].
- **Why stateful cloud firewalls do NOT fail this way:** **AWS Security Groups** [[56](../../REFERENCES.md#reference-56)], **Azure Network Security Groups (NSGs)** [[58](../../REFERENCES.md#reference-58)], and **Google Cloud VPC Firewall Rules** [[60](../../REFERENCES.md#reference-60)] are all **stateful**; once the inbound `SYN` is permitted, return `SYN-ACK` and established flow packets are allowed automatically. (Note: connectionless UDP flows have no `SYN-ACK` handshake and rely on stateful idle timers instead [[72](../../REFERENCES.md#reference-72)].)

### 3. Capture 1C: `4,180 CLOSE-WAIT` Sockets

- **Application bug, NOT a network outage:** In TCP (`RFC 9293`), `CLOSE-WAIT` means the remote peer already closed its half of the connection (`FIN` received and `ACK`ed), and the **local application process on `10.140.2.15` has failed to call `close()`** on its socket [[69](../../REFERENCES.md#reference-69)]. Accumulating `4,180` leaked file descriptors eventually triggers *"too many open files."* (By contrast, normal `TIME-WAIT` sockets are held briefly by the active closer.)

### 4. No-Shell Cloud Packet Capture Equivalents

- **Microsoft Azure:** **Azure Network Watcher Packet Capture** runs scoped, time- and size-bounded captures on target VMs/VMSS via extension and writes `.cap` files to Azure Storage or local disk without manual SSH [[83](../../REFERENCES.md#reference-83)].
- **Google Cloud:** **VPC Packet Mirroring** clones ingress/egress packets from selected subnet or tag-matched VMs to a customer-managed internal load balancer collector [[84](../../REFERENCES.md#reference-84)].
- **AWS VPC Traffic Mirroring exclusions:** Does **not** mirror AWS-internal instance metadata traffic (`169.254.169.254`) or Amazon DNS traffic [[82](../../REFERENCES.md#reference-82)].

---

## Part 2: Worked Solutions: Path MTU Blackhole, Byte Math & `mtr` (Artefact 2)

### 1. Why `mtr` Hop 3 (`65.0%` Loss) Is a False Alarm

Routers prioritise forwarding transit packets in hardware over generating ICMP *Time Exceeded* replies on their control-plane CPU (Control Plane Policing / CoPP) [[81](../../REFERENCES.md#reference-81)]. Because Hop 4 (`10.40.10.1`) and final destination `10.40.10.20` show **`0.0%` loss**, packets are traversing Hop 3 without any actual forwarding loss; true path loss appears only when loss **persists from the faulty hop all the way through the final destination** [[81](../../REFERENCES.md#reference-81), [70](../../REFERENCES.md#reference-70)].

### 2. Exact IP/ICMP/TCP Byte Arithmetic (Tunnel MTU = `1400` Bytes)

- **Maximum ICMP payload (`-s`) for `1400`-byte IPv4 tunnel (`DF=1`):**
  $$1400 - (20\text{ B IPv4} + 8\text{ B ICMP}) = \mathbf{1372\text{ bytes}}$$
  *(Confirms why `-s 1360` [`1388` B total] passed while `-s 1472` [`1500` B total] vanished silently.)*
- **Maximum base TCP MSS for `1400`-byte IPv4 tunnel:**
  $$1400 - (20\text{ B IPv4} + 20\text{ B TCP}) = \mathbf{1360\text{ bytes}}$$
  *(With `12`-byte TCP timestamps option: $1360 - 12 = \mathbf{1348\text{ bytes}}$ data payload.)*
- **Why `tcpdump` `length 1448` failed:**
  $$1448\text{ B payload} + 20\text{ B IPv4} + 20\text{ B TCP} + 12\text{ B TCP timestamps} = \mathbf{1500\text{ bytes}} > 1400\text{ B tunnel MTU}$$
  Because `DF=1` was set and ICMP *Fragmentation Needed* was blocked by `dc-ams-01`'s weekend firewall rule, the sender retransmitted `1448`-byte segments repeatedly (`+1s`, `+2s` RTO) into a **Path MTU blackhole** [[76](../../REFERENCES.md#reference-76), [71](../../REFERENCES.md#reference-71)].

### 3. IPv4 vs. IPv6 PMTUD Requirements & Mitigations

- **IPv4:** Permit **ICMP Type 3, Code 4 (*Fragmentation Needed and DF Set*)** [[73](../../REFERENCES.md#reference-73), [76](../../REFERENCES.md#reference-76)].
- **IPv6:** Permit **ICMPv6 Type 2 (*Packet Too Big*)**; essential because IPv6 explicitly forbids intermediate router fragmentation [[63](../../REFERENCES.md#reference-63), [78](../../REFERENCES.md#reference-78), [77](../../REFERENCES.md#reference-77)]. (For datagram transports, **PLPMTUD** [`RFC 8899`] probes path sizes without depending solely on ICMP [[79](../../REFERENCES.md#reference-79)].)
- **Gateway mitigation:** Enable **TCP MSS clamping** (`<= 1360` bytes for a `1400`-byte tunnel) on the IPsec VPN gateway, while keeping cloud VPC MTU limits in mind (AWS EC2 supports up to `9001` intra-VPC but `1500` over internet/standard tunnels [[74](../../REFERENCES.md#reference-74)]; Google Cloud VPC defaults to `1460` and supports `1300`–`8896` [[75](../../REFERENCES.md#reference-75)]). Also remember to use RFC 5737 (`198.51.100.0/24`, `203.0.113.0/24`) and RFC 9637 (`3fff::/20`) documentation prefixes when sanitising traces [[66](../../REFERENCES.md#reference-66), [67](../../REFERENCES.md#reference-67)].

---

## Part 3: Worked Solutions: NAT / SNAT Port Exhaustion (Artefact 3)

### 1. SNAT Exhaustion Calculation

- **Concurrent demand to single destination `203.0.113.50:443`:**
  $$120\text{ workers} \times 500\text{ connections/worker} = \mathbf{60{,}000\text{ concurrent connections}}$$
- **AWS NAT Gateway single-EIP ceiling:** `55,000` simultaneous connections per destination IP:port per Elastic IP [[80](../../REFERENCES.md#reference-80), [57](../../REFERENCES.md#reference-57)].
- **Shortfall:** $60{,}000 - 55{,}000 = \mathbf{5{,}000\text{ connections dropped}}$ (triggering `ErrorPortAllocation` spikes in CloudWatch [[57](../../REFERENCES.md#reference-57)]).

### 2. Mitigations & Azure NAT Gateway Contrast

- **Application fix:** Enable HTTP keep-alive / persistent connection pooling so `120` workers reuse far fewer concurrent TCP 5-tuples instead of opening `500` sockets each.
- **Infrastructure fix:** Associate a second Elastic IP to the AWS NAT Gateway (`2 × 55,000 = 110,000` connections to `203.0.113.50:443`, bringing utilisation to $60{,}000 / 110{,}000 = \mathbf{54.5\%}$), or route supported services via private endpoints [[57](../../REFERENCES.md#reference-57)].
- **Azure NAT Gateway contrast:** Provides **`64,512` SNAT ports per public IP address** across up to `16` public IPs (`1,032,192` SNAT ports total) [[59](../../REFERENCES.md#reference-59)].

---

## Part 4: Worked Solutions: AI Audit & Customer Reply (Artefact 4)

### 1. Three Errors in the Flawed AI Suggestion

1. **Worsens the MTU blackhole:** Setting VPN interface MTU to `9001` (jumbo frames are limited to supported intra-VPC paths, not internet IPsec tunnels [[74](../../REFERENCES.md#reference-74)]) while **blocking all ICMP** guarantees PMTUD fails completely [[76](../../REFERENCES.md#reference-76), [77](../../REFERENCES.md#reference-77)].
2. **Severe least-privilege security breach:** Opening `0.0.0.0/0` inbound and outbound on all ports exposes production subnets instead of permitting only the required ephemeral return range on stateless NACLs [[56](../../REFERENCES.md#reference-56)].
3. **Misdiagnoses `mtr` CoPP:** Blocking ICMP does not "fix" Hop 3 `mtr` loss (which was harmless router rate-limiting) and breaks legitimate diagnostic/PMTUD feedback [[81](../../REFERENCES.md#reference-81)].

### 2. Model Collaborative Customer Reply (`CASE-2026-0904`)

> *"Hi Northbridge team: we reviewed the `mtr`, `ping -M do`, and `tcpdump` captures for `portal.northbridge-freight.example` (`CASE-2026-0904`). Good news on the cloud path: `0.0%` loss at final destination `10.40.10.20` confirms the `65%` loss at Hop 3 is normal router ICMP rate-limiting rather than backbone drops. Instead, the `ping -M do` results (`-s 1360` passes vs. `-s 1472` fails) and `1448`-byte TCP retransmits pinpoint a **Path MTU blackhole** across the `1400`-byte IPsec tunnel because ICMP Type 3 Code 4 (*Fragmentation Needed*) replies are not reaching `10.140.2.15`. Could your Amsterdam firewall team permit ICMP Type 3 Code 4 and verify TCP MSS clamping (`<= 1360` bytes) on the VPN gateway? I will stay on this case to verify a 45 KB manifest upload with you once applied."*

---

## Part 5: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately distinguishes stateful SGs/NSGs/VPC Firewalls from stateless AWS NACLs, recognises RFC 1918 vs. RFC 5737/9637 scopes, and knows cloud Traffic Mirroring / Packet Capture options without SSH. | Treats AWS NACLs as stateful or assumes `ping` proves TCP `443` health. |
| **2. Collect & Verify** | Reads `ss` (`127.0.0.1` bind, `SYN-SENT`, `CLOSE-WAIT`), `tcpdump` (`[R.]` vs. `1448`-byte retransmits), and `mtr` (CoPP Hop 3 false loss) without over-claiming. | Blames the cloud backbone based on Hop 3 `mtr` loss or mistakes `CLOSE-WAIT` for a firewall drop. |
| **3. Discriminate & Isolate** | Computes exact `1372`-byte ICMP payload, `1360`-byte TCP MSS, `1500`-byte failing segment, and `60,000 vs. 55,000` (`5,000` shortfall / `54.5%` on 2 EIPs) SNAT exhaustion math, naming ICMP Type 3 Code 4 & ICMPv6 Type 2. | Uses wrong header offsets, overlooks missing NACL outbound ephemeral ports, or blames PostgreSQL routing for a loopback bind. |
| **4. Act, Escalate & Communicate** | Rejects all 3 errors in the AI suggestion (`MTU 9001`, `0.0.0.0/0`, blocking ICMP) and writes a clear, blame-free handoff to Northbridge's firewall team. | Accepts `0.0.0.0/0` or `MTU 9001` from AI or blames the customer's team defensively. |
