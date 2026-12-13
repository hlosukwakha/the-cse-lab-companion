# Lab 4: Hybrid Network Triage: `RST` vs. Drop, Stateless NACLs, PMTUD Blackholes, and SNAT Exhaustion

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 4, §4.9, *Hybrid network triage*, page 55 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** Editorially reviewed synthetic/tabletop exercise; no live service reproduction was performed. The optional privileged network namespace track has not been executed.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 4: Networking Fundamentals for Remote Support

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–4 offline packet/socket/metric forensics); optional Part 5 Linux `ip netns` harness tagged `[NOT-YET-TESTED]` (syntax-verified via `bash -n`, not executed in this sandbox because `ip`/root `CAP_NET_ADMIN` is unavailable)
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (no cloud account or paid infrastructure required)
- **Prerequisites:** Read Chapter 4, especially §4.2–§4.7.
- **Synthetic Data Notice:** All environments (**Northbridge Freight Logistics** `dc-ams-01` `10.40.10.0/24` ↔ `vpc-prod-eu` `10.140.0.0/16`), hostnames (`portal.northbridge-freight.example`, RFC 2606), ticket identifiers (`CASE-2026-0904`), RFC 5737 documentation IPs (`198.51.100.0/24`, `203.0.113.0/24`), RFC 9637 documentation IPv6 prefixes (`2001:db8::/32`, `3fff::/20`), and CLI captures are 100% synthetic.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Separate Internet-layer routing, Transport-layer handshakes, and stateful versus stateless cloud firewall rules across hybrid environments.
2. **Collect and verify:** Read `ss`, `ip route`, `ping -M do`, `mtr`, and `tcpdump` outputs accurately; distinguishing what each utility proves from what it cannot prove (and when to use cloud Traffic Mirroring / Packet Capture without shell access).
3. **Discriminate and isolate:** Differentiate immediate TCP `RST` (`Connection refused`), silent firewall drops, stateless AWS NACL ephemeral return-port failures, `CLOSE-WAIT` socket leaks, Path MTU blackholes, and NAT Gateway SNAT port exhaustion.
4. **Act, escalate, and communicate:** Assemble an evidence-backed network handoff for an on-premises firewall team and reject an unsafe AI-generated firewall/MTU recommendation.

---

## Synthetic Diagnostic Bundle (`CASE-2026-0904`, Northbridge Freight Logistics)

Inspect the four synthetic artefacts below and complete Parts 1–4 before checking [worked solutions](answers.md).

### Artefact 1: Socket, Routing & Wire Captures (Three Distinct Failures)

**Capture 1A: Client in `vpc-prod-eu` (`10.140.2.15`) connecting to internal PostgreSQL (`10.140.3.10:5432`):**
```text
$ ip route get 10.140.3.10
10.140.3.10 via 10.140.2.1 dev eth0 src 10.140.2.15 uid 1000

$ tcpdump -nn -i eth0 host 10.140.3.10 and port 5432
07:12:01.001102 IP 10.140.2.15.49812 > 10.140.3.10.5432: Flags [S], seq 1001, win 64240, options [mss 1460], length 0
07:12:01.001580 IP 10.140.3.10.5432 > 10.140.2.15.49812: Flags [R.], seq 0, ack 1002, win 0, length 0

# On host 10.140.3.10:
$ ss -tulpn | grep 5432
tcp  LISTEN 0  128  127.0.0.1:5432  0.0.0.0:*  users:(("postgres",pid=1842,fd=6))
```

**Capture 1B: Client in `vpc-prod-eu` (`10.140.2.15`) connecting to a new subnet (`10.140.4.25:443`) after a stateless AWS NACL edit:**
```text
# On client 10.140.2.15:
$ ss -tan state syn-sent
Recv-Q Send-Q Local Address:Port   Peer Address:Port
0      1      10.140.2.15:51420    10.140.4.25:443

# On server 10.140.4.25 (captured via AWS VPC Traffic Mirroring — no SSH needed):
07:15:00.100 IP 10.140.2.15.51420 > 10.140.4.25.443: Flags [S], seq 2001, length 0
07:15:00.101 IP 10.140.4.25.443 > 10.140.2.15.51420: Flags [S.], seq 8001, ack 2002, length 0
07:15:01.105 IP 10.140.2.15.51420 > 10.140.4.25.443: Flags [S], seq 2001, length 0
07:15:03.112 IP 10.140.2.15.51420 > 10.140.4.25.443: Flags [S], seq 2001, length 0
```
*AWS Subnet NACL on `10.140.4.0/24`:* Inbound Rule `100` ALLOW TCP `443` from `10.140.2.0/24`; Outbound Rule `100` ALLOW TCP `443` to `10.140.2.0/24`; Default Rule `*` DENY ALL.

**Capture 1C: Application node (`10.140.2.15`) reporting *"too many open files"* during steady traffic:**
```text
$ ss -tan | awk 'NR>1 {print $1}' | sort | uniq -c
   14 ESTABLISHED
   22 TIME-WAIT
 4180 CLOSE-WAIT
```

---

### Artefact 2: Northbridge Hybrid VPN Path MTU Blackhole & `mtr` Output (`CASE-2026-0904`)

Client `10.140.2.15` (`vpc-prod-eu`, `portal.northbridge-freight.example`) sends 45 KB manifests to `10.40.10.20` (`dc-ams-01`) over an IPsec VPN whose real tunnel MTU is **`1400` bytes**. Weekend change on `dc-ams-01` firewall: *"Block all ICMP except Echo Request/Reply."*

```text
$ ping -c 4 -M do -s 1472 10.40.10.20
PING 10.40.10.20 (10.40.10.20) 1472(1500) bytes of data.
--- 10.40.10.20 ping statistics ---
4 packets transmitted, 0 received, 100% packet loss, time 3061ms

$ ping -c 4 -M do -s 1360 10.40.10.20
PING 10.40.10.20 (10.40.10.20) 1360(1388) bytes of data.
--- 10.40.10.20 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, rtt avg 11.4 ms

$ mtr -rwzc 50 10.40.10.20
HOST: app-eu-01              Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 10.140.2.1            0.0%    50    0.4   0.4   0.3   0.6   0.1
  2.|-- 10.140.0.254          0.0%    50    1.1   1.2   1.0   1.5   0.1
  3.|-- 198.51.100.1         65.0%    50    8.2   8.4   7.9   9.5   0.4
  4.|-- 10.40.10.1            0.0%    50   10.8  10.9  10.5  11.6   0.2
  5.|-- 10.40.10.20           0.0%    50   11.2  11.3  11.0  11.8   0.2

$ tcpdump -nn -i eth0 host 10.40.10.20 and port 443
07:36:10.010 IP 10.140.2.15.52104 > 10.40.10.20.443: Flags [S], options [mss 1460,ts ...], length 0
07:36:10.021 IP 10.40.10.20.443 > 10.140.2.15.52104: Flags [S.], options [mss 1460,ts ...], length 0
07:36:10.021 IP 10.140.2.15.52104 > 10.40.10.20.443: Flags [.], ack 1, length 0
07:36:10.024 IP 10.140.2.15.52104 > 10.40.10.20.443: Flags [.], seq 1:1449, length 1448
07:36:11.028 IP 10.140.2.15.52104 > 10.40.10.20.443: Flags [.], seq 1:1449, length 1448
07:36:13.036 IP 10.140.2.15.52104 > 10.40.10.20.443: Flags [.], seq 1:1449, length 1448
```

---

### Artefact 3: NAT Gateway SNAT Port Exhaustion Metrics (Synthetic)

Northbridge's batch customs sync runs **`120` worker pods** inside private subnets behind a single **AWS NAT Gateway** (with **`1` Elastic IP**). Each worker opens **`500` concurrent non-pooled TCP connections** to the same external partner API endpoint (`203.0.113.50:443`). CloudWatch reports `ErrorPortAllocation` jumping from `0` to `4,890` per minute, while `ActiveConnectionCount` plateaus at `55,000`.

---

### Artefact 4: Flawed AI Troubleshooting Suggestion (`CASE-2026-0904`)

> *"To fix the `CASE-2026-0904` upload timeouts and NACL drops immediately: open `0.0.0.0/0` inbound and outbound on all ports in your AWS Security Group and NACL, raise the VPN interface MTU to `9001` for maximum throughput, and block all ICMP traffic to stop `mtr` packet loss."*

---

## Part 1: Reading TCP & Firewall Signatures (Artefact 1)

1. **Capture 1A (`RST`):** Why did `10.140.3.10` return `[R.]` immediately (`0.48 ms`), and what single line of `ss` output confirms the exact root cause? Does basic L3 routing work?
2. **Capture 1B (Stateless NACL):** Notice the server (`10.140.4.25`) *received* `SYN` and *sent* `SYN-ACK`, yet the client stayed in `SYN-SENT` and retransmitted `SYN` at `+1s` and `+3s` (`RFC 6298` RTO backoff). Which specific NACL rule is missing, and why would an **AWS Security Group**, **Azure NSG**, or **Google Cloud VPC Firewall** NOT fail this way?
3. **Capture 1C (`CLOSE-WAIT`):** Is `4,180 CLOSE-WAIT` sockets a firewall/routing outage or an application bug? Explain which side closed first and what the local process failed to do.
4. **No-shell packet capture:** In Capture 1B, we captured packets on `10.140.4.25` without SSH using AWS VPC Traffic Mirroring. Name the equivalent cloud-native packet-capture/mirroring service on **Microsoft Azure** and **Google Cloud**, and note two traffic types AWS Traffic Mirroring does **not** mirror.

---

## Part 2: Path MTU Blackhole, Byte Math & `mtr` Interpretation (Artefact 2)

1. **`mtr` Hop 3 discrimination:** Explain why `65.0%` loss at Hop 3 (`198.51.100.1`) with `0.0%` loss at Hop 4 and final destination `10.40.10.20` does **not** prove cloud backbone packet loss.
2. **Exact IP/ICMP/TCP byte math:** Given a `1400`-byte IPsec tunnel MTU (with `20`-byte IPv4 header, `8`-byte ICMP header, `20`-byte base TCP header, and `12`-byte TCP timestamps option):
   - Calculate the **maximum ICMP payload (`-s`)** that traverses the `1400`-byte tunnel with `DF=1`.
   - Calculate the **maximum base TCP MSS** (and effective TCP data payload with `12`-byte timestamps) that fits inside `1400` bytes.
   - Verify why `tcpdump` showed `length 1448` failing (`1448 + 20 + 20 + 12 = ?`).
3. **IPv4 vs. IPv6 PMTUD fix:** Name the exact **IPv4 ICMP** message (Type & Code) and **IPv6 ICMPv6** message (Type) that must be permitted across firewalls so PMTUD functions cleanly, plus one gateway-level mitigation for TCP over IPsec VPNs.

---

## Part 3: NAT / SNAT Port Exhaustion Audit (Artefact 3)

1. **Capacity math:** Calculate Northbridge's total concurrent outbound connection demand (`120 × 500`) against a single-EIP AWS NAT Gateway's per-destination limit (`55,000`). How many simultaneous connections exceed the ceiling?
2. **Mitigations & Azure contrast:** Give **two** fixes for Northbridge (one application-level, one infrastructure-level: calculating new utilisation if a 2nd Elastic IP is attached), and state the per-public-IP SNAT port capacity (`64,512` × up to `16` public IPs) on **Azure NAT Gateway**.

---

## Part 4: Auditing the Flawed AI Suggestion & Drafting Customer Reply (Artefact 4)

1. Identify **three** distinct technical or security errors in Artefact 4's AI recommendation.
2. Draft a concise (4–5 sentence) collaborative reply to Northbridge's network team sharing the `CASE-2026-0904` evidence cleanly without blaming them.

---

## Part 5 (Optional Local Track): Linux `ip netns` Reproduction (`RST`, `DROP` vs. `REJECT`, and PMTUD Blackhole) (`[NOT-YET-TESTED]`)

If you have a disposable local Linux VM with `sudo` privileges, you can reproduce all three transport/network failure modes from Chapter 4; (1) immediate TCP `RST` on a closed port, (2) explicit silent firewall `DROP` versus `REJECT --reject-with tcp-reset`, and (3) the `CASE-2026-0904` Path MTU blackhole; at `$0` cost using `ip netns` (`linux-man-net-tools`) with RFC 5737 documentation IPs (`198.51.100.0/24` and `203.0.113.0/24`) and automatic `# Abort rather than risk deleting or modifying pre-existing namespaces or links.
for ns in nb-cloud nb-router nb-dc; do
  if ip netns list | awk '{print $1}' | grep -Fxq "$ns"; then
    echo "Existing namespace $ns; aborting." >&2; exit 1
  fi
done
for link in veth-c veth-rc veth-rd veth-d; do
  if ip link show "$link" >/dev/null 2>&1; then
    echo "Existing interface $link; aborting." >&2; exit 1
  fi
done
trap cleanup EXIT`:

```bash
#!/usr/bin/env bash
# Optional local Linux ip-netns lab script [NOT-YET-TESTED]
# Run ONLY on a local disposable Linux workstation/VM with root privileges (sudo).
# Demonstrates: (1) TCP RST on closed port, (2) silent firewall DROP vs REJECT, (3) PMTUD blackhole.
set -euo pipefail

cleanup() {
  ip netns del nb-cloud 2>/dev/null || true
  ip netns del nb-router 2>/dev/null || true
  ip netns del nb-dc 2>/dev/null || true
}
# Abort rather than risk deleting or modifying pre-existing namespaces or links.
for ns in nb-cloud nb-router nb-dc; do
  if ip netns list | awk '{print $1}' | grep -Fxq "$ns"; then
    echo "Existing namespace $ns; aborting." >&2; exit 1
  fi
done
for link in veth-c veth-rc veth-rd veth-d; do
  if ip link show "$link" >/dev/null 2>&1; then
    echo "Existing interface $link; aborting." >&2; exit 1
  fi
done
trap cleanup EXIT

# 1. Create three isolated namespaces simulating vpc-prod-eu <-> vpn-router <-> dc-ams-01
ip netns add nb-cloud
ip netns add nb-router
ip netns add nb-dc

# 2. Wire virtual Ethernet pairs (1500 MTU on cloud side, 1400 MTU on simulated IPsec link)
ip link add veth-c type veth peer name veth-rc
ip link add veth-rd type veth peer name veth-d
ip link set veth-c netns nb-cloud
ip link set veth-rc netns nb-router
ip link set veth-rd netns nb-router
ip link set veth-d netns nb-dc

ip -n nb-cloud addr add 198.51.100.2/24 dev veth-c
ip -n nb-cloud link set lo up && ip -n nb-cloud link set veth-c mtu 1500 up
ip -n nb-cloud route add default via 198.51.100.1

ip -n nb-router addr add 198.51.100.1/24 dev veth-rc
ip -n nb-router addr add 203.0.113.1/24 dev veth-rd
ip -n nb-router link set lo up
ip -n nb-router link set veth-rc mtu 1500 up
ip -n nb-router link set veth-rd mtu 1400 up
ip netns exec nb-router sysctl -qw net.ipv4.ip_forward=1

ip -n nb-dc addr add 203.0.113.2/24 dev veth-d
ip -n nb-dc link set lo up && ip -n nb-dc link set veth-d mtu 1400 up
ip -n nb-dc route add default via 203.0.113.1

# Helper: bounded TCP connect probe using Python 3 stdlib (no external nc dependency)
tcp_probe() {
  ip netns exec nb-cloud python3 -c '
import socket, sys, time
t0 = time.monotonic()
try:
    with socket.create_connection(("203.0.113.2", 5432), timeout=2.0):
        print("CONNECTED")
except Exception as exc:
    print(f"{type(exc).__name__} after {time.monotonic()-t0:.2f}s: {exc}")
'
}

echo "--- Test 1: Closed port 5432 -> immediate TCP RST (ConnectionRefusedError) ---"
ip netns exec nb-dc ss -tulpn
tcp_probe

echo "--- Test 2A: Explicit silent firewall DROP -> TimeoutError (no RST) ---"
ip netns exec nb-router iptables -A FORWARD -d 203.0.113.2 -p tcp --dport 5432 -j DROP
tcp_probe
ip netns exec nb-router iptables -D FORWARD -d 203.0.113.2 -p tcp --dport 5432 -j DROP

echo "--- Test 2B: Explicit firewall REJECT (tcp-reset) -> immediate ConnectionRefusedError ---"
ip netns exec nb-router iptables -A FORWARD -d 203.0.113.2 -p tcp --dport 5432 -j REJECT --reject-with tcp-reset
tcp_probe
ip netns exec nb-router iptables -D FORWARD -d 203.0.113.2 -p tcp --dport 5432 -j REJECT --reject-with tcp-reset

echo "--- Test 3: Path MTU blackhole (1500 -> 1400 MTU with blocked ICMP Frag-Needed) ---"
ip netns exec nb-router iptables -A OUTPUT -p icmp --icmp-type fragmentation-needed -j DROP
ip netns exec nb-cloud ping -c 2 -M do -s 1360 203.0.113.2
ip netns exec nb-cloud ping -c 2 -W 1 -M do -s 1472 203.0.113.2 || echo "Observed expected 100% loss (PMTUD blackhole)"

echo "--- Fix: allow ICMP Frag-Needed and re-test 1472B payload ---"
ip netns exec nb-router iptables -D OUTPUT -p icmp --icmp-type fragmentation-needed -j DROP
ip netns exec nb-cloud ping -c 2 -W 1 -M do -s 1472 203.0.113.2 || echo "Observed immediate ICMP Frag-Needed (mtu=1400) instead of silent blackhole"
```

*(Validation transparency: This script has been syntax-checked via `bash -n` only; because this sandbox lacks `ip` and root `CAP_NET_ADMIN`, live namespace execution has not been performed and the optional track retains its `[NOT-YET-TESTED]` tag. All primary Parts 1–4 are complete offline `[SYNTHETIC-ARTIFACT]` exercises requiring zero root privileges or cleanup.)*
