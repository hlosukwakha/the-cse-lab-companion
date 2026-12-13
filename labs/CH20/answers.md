# Lab 20 Answer Key & Rubric: Kubernetes Probes, `EndpointSlices`, Storage, `NetworkPolicies`, DNS, and Managed Clouds

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 20, §20.8, *Kubernetes workload diagnostics*, page 263.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Check previous logs, describe/events and termination reason. A startup probe allowing >55 s plus margin prevents premature liveness restarts; readiness should gate traffic independently.
2. Selector mismatch app=invoice-api vs app=invoice-worker explains absent matching endpoints. Check EndpointSlices and readiness before changing networking.
3. RWO is node-scoped, not necessarily single-pod; check CSI support, zone affinity, scheduling events and access mode needed for cross-node use (often RWX).
4. Inspect DNS egress policy including UDP/TCP 53, actual resolver and search/ndots behaviour; compare absolute-name resolution in authorised test environment.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 20: Kubernetes Fundamentals and Diagnostics

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; optional Part 6 Python 3 Kubernetes manifest auditor `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Probe Hygiene & `CrashLoopBackOff` (Artefact 1)

1. **Two probe flaws on `billing-api` (`eks-prod-eu`):**
   - **Missing `Startup` probe:** With `delay=0s`, `period=10s`, and `failureThreshold=3`, `kubelet` kills the container after `30 s`; before the `55 s` JVM warmup completes; locking `billing-api` into `CrashLoopBackOff` [[378](../../REFERENCES.md#reference-378)].
   - **DB-coupled `Liveness` probe:** Pointing Liveness at `/health/db` turns a `20 s` PostgreSQL blip into a cluster-wide restart storm because failing Liveness probes instruct `kubelet` to kill and restart healthy app containers [[378](../../REFERENCES.md#reference-378)].
2. **Exact `kubectl` diagnostics & fixes:**
   - Retrieve logs from the *previous* crashed container instance with **`kubectl logs billing-api-7d9f8c-x4k2p -c billing-api --previous -n billing`** (paired with `kubectl describe pod` and `kubectl top pods`) [[386](../../REFERENCES.md#reference-386)].
   - **Remediation:** Add a **`Startup` probe** (`failureThreshold: 12`, `periodSeconds: 10` = `120 s` warmup allowance) to disable Liveness/Readiness during boot, point **`Liveness`** strictly at a shallow in-process `/livez` check, and use **`Readiness`** to remove traffic cleanly from `EndpointSlices` without restarting containers [[378](../../REFERENCES.md#reference-378), [377](../../REFERENCES.md#reference-377)].

---

## Part 2: Worked Solutions: Empty `EndpointSlices` & Gateway API (Artefact 2)

1. **`invoice-svc` empty `EndpointSlices`:** Seeing `0` `EndpointSlices` while `3/3` `invoice-worker` Pods are `Running` proves traffic never reached the Pods (falsifying a VPC firewall or `kube-proxy` outage): the Service selector (`app=invoice-api`) mismatches the Pod labels (`app=invoice-worker`) [[377](../../REFERENCES.md#reference-377)]. Aligning the selector to `app=invoice-worker` immediately populates all `3` ready Pod IPs. *(Two other causes of empty `EndpointSlices` / failed Service routing: `targetPort` mismatch against the container's listening port, and failing `Readiness` probes removing Pod IPs [[377](../../REFERENCES.md#reference-377), [378](../../REFERENCES.md#reference-378)].)*
2. **Gateway API vs. Ingress:** **Kubernetes Gateway API** (`GatewayClass`, `Gateway`, `HTTPRoute`, `GRPCRoute`) replaces annotation-heavy legacy `Ingress` with role-oriented separation between platform infrastructure (`Gateway`) and app routing (`HTTPRoute`), native traffic splitting, and cross-namespace policy controls [[379](../../REFERENCES.md#reference-379)].

---

## Part 3: Worked Solutions: Stateful Storage, `NetworkPolicies` & `ndots:5` DNS (Artefact 3)

1. **`customs-sync` `ReadWriteOnce` PVC & `WaitForFirstConsumer`:** A `ReadWriteOnce` (`RWO`) cloud block disk can mount read-write on only one node at a time, so scaling a `Deployment` to `2` replicas across nodes causes `Multi-Attach` failures; use a **`StatefulSet`** (`volumeClaimTemplates`, giving each ordinal Pod its own dedicated PVC) or a `ReadWriteMany` file share, and set `StorageClass` **`volumeBindingMode: WaitForFirstConsumer`** so volumes provision in the exact Availability Zone where the Pod is scheduled [[383](../../REFERENCES.md#reference-383), [376](../../REFERENCES.md#reference-376)].
2. **Egress `NetworkPolicy` & GKE `ndots:5` DNS amplification:**
   - Default-deny egress (`policyTypes: ["Egress"]`, `egress: []`) blocks **UDP and TCP port `53`** to CoreDNS / `kube-dns`; always add an explicit DNS egress allow rule for UDP/TCP `53` [[382](../../REFERENCES.md#reference-382)].
   - With `ndots:5` and `4` search domains, `api.customs-partner.example` (`2` dots `< 5`) fires **`4` failed cluster-domain queries + `1` final FQDN query = `5` DNS queries per lookup**! Deploy **NodeLocal DNSCache** (per-node DaemonSet cache over TCP) and use trailing-dot FQDNs (`api.customs-partner.example.`) or `dnsConfig` `ndots:2` where appropriate to cut `kube-dns` load dramatically [[380](../../REFERENCES.md#reference-380), [381](../../REFERENCES.md#reference-381)].

---

## Part 4: Worked Solutions: Architecture, QoS, RBAC, Secrets & Managed Clouds (Artefact 4)

1. **Control plane, worker nodes & controllers:** Control plane = `kube-apiserver`, `etcd`, `kube-scheduler`, and `kube-controller-manager`; worker nodes = `kubelet`, CRI (**`containerd` Runtime V2** shims), and `kube-proxy` [[369](../../REFERENCES.md#reference-369), [351](../../REFERENCES.md#reference-351)]. Controllers: **`Deployment`** (stateless rolling updates), **`StatefulSet`** (stable identities/PVCs), **`DaemonSet`** (one Pod per eligible node), and **`Job`** (finite batch completion) [[376](../../REFERENCES.md#reference-376)].
2. **QoS, Taints, `ImagePullBackOff`, RBAC & Secrets:**
   - **Pod QoS & eviction order:** **`BestEffort`** (no requests/limits: evicted *first* under node memory pressure) → **`Burstable`** (partial requests/limits) → **`Guaranteed`** (`requests == limits` for CPU and memory on every container: evicted *last*) [[384](../../REFERENCES.md#reference-384), [375](../../REFERENCES.md#reference-375)].
   - **Taints & `ImagePullBackOff`:** A `NoSchedule` node taint keeps Pods without a matching `Toleration` in `Pending` [[375](../../REFERENCES.md#reference-375)]; `:latest` defaults to `imagePullPolicy: Always`, triggering `ImagePullBackOff` on restarts whenever registry credentials, tags, or rate limits fail [[385](../../REFERENCES.md#reference-385)].
   - **RBAC, dry-run & Secrets:** Audit RBAC with **`kubectl auth can-i <verb> <resource> --as=system:serviceaccount:<ns>:<sa> -n <ns>`**, validate manifests safely against live Admission Controllers with **`kubectl apply --dry-run=server`**, and remember Kubernetes `Secret` YAML is unencrypted Base64 requiring **etcd encryption at rest** and strict Secret RBAC [[373](../../REFERENCES.md#reference-373), [386](../../REFERENCES.md#reference-386), [374](../../REFERENCES.md#reference-374)].
   - **Managed-Kubernetes shared responsibility (Dec 2026):** **AWS EKS Auto Mode** automates control plane + node provisioning/patching/add-ons (pair with **EKS Pod Identity** over legacy IRSA) [[370](../../REFERENCES.md#reference-370), [278](../../REFERENCES.md#reference-278)]; **Azure AKS Automatic** adds pre-configured managed nodes & security baselines over **AKS Standard** [[371](../../REFERENCES.md#reference-371)]; **Google Cloud GKE Autopilot** manages nodes and enforces hardened defaults (blocking privileged pods / hostPath writes) over **GKE Standard** [[372](../../REFERENCES.md#reference-372)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Four Severe Flaws Caught in Artefact 5

1. **Destroys cluster RBAC:** Binding `cluster-admin` grants unrestricted cluster-wide takeover; diagnose exact missing permissions with `kubectl auth can-i` and grant least-privilege `Role`s [[373](../../REFERENCES.md#reference-373)].
2. **Breaks node isolation & fails on GKE Autopilot:** Deploying `--privileged` `hostPID`/`hostPath` pods exposes the entire host and violates GKE Autopilot guardrails; use **`kubectl debug`** ephemeral containers instead [[386](../../REFERENCES.md#reference-386), [372](../../REFERENCES.md#reference-372)].
3. **Leaks plaintext credentials into Git:** Base64 is trivial reversible encoding, *not* encryption; use etcd encryption at rest and external secret managers [[374](../../REFERENCES.md#reference-374)].
4. **Causes cascading restart storms:** Keeping Liveness wired to `/health/db` kills healthy application Pods whenever PostgreSQL briefly blips [[378](../../REFERENCES.md#reference-378)].

### 2. Model Customer Reply (`CASE-2026-4308`)

> *"Hi team: we isolated all four Kubernetes issues in `CASE-2026-4308` cleanly from your `kubectl describe` and `EndpointSlice` captures. First, `billing-api` entered `CrashLoopBackOff` because its `30 s` Liveness probe fired before the `55 s` JVM warmup completed; and pointing Liveness at `/health/db` triggered cascading restarts during DB blips; adding a `Startup` probe and keeping `Liveness` strictly on a shallow `/livez` endpoint will stabilise the Deployment cleanly. Second, `invoice-svc` timed out because its selector (`app=invoice-api`) did not match the Pods' label (`app=invoice-worker`), leaving `0` ready `EndpointSlices`; updating the selector restores routing immediately. Third, please keep your egress `NetworkPolicy` enabled and add an explicit rule permitting UDP/TCP port `53` to cluster DNS, while moving `customs-sync`'s `ReadWriteOnce` volume to a `StatefulSet` with `WaitForFirstConsumer`. Finally, enabling **NodeLocal DNSCache** on `gke-customs-eu` (alongside trailing-dot FQDNs or `ndots` tuning) will remove the `5x` `ndots:5` search load on `kube-dns`. Let us validate the updated manifests with `kubectl apply --dry-run=server` together!"*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately maps control plane vs. worker nodes (`containerd`), controllers (`Deployment`/`StatefulSet`/`DaemonSet`/`Job`), Gateway API, QoS classes, and EKS Auto Mode / AKS Automatic / GKE Autopilot boundaries. | Attempts to fix Kubernetes Pods by SSHing into a worker node and editing container files manually. |
| **2. Collect & Verify** | Uses `kubectl describe`, `kubectl logs --previous`, `kubectl get endpointslices`, `kubectl auth can-i`, `kubectl apply --dry-run=server`, and `kubectl debug` without node SSH; runs Part 6 auditor PASS. | Runs `kubectl logs` without `--previous` during a `CrashLoopBackOff` or skips checking `EndpointSlices`. |
| **3. Discriminate & Isolate** | Proves `30 s < 55 s` missing Startup probe + `/health/db` Liveness coupling, empty `EndpointSlices` selector mismatch, `RWO` multi-attach conflict, egress `NetworkPolicy` missing port `53`, and `5x` `ndots:5` amplification. | Blames `kube-proxy` or EKS control plane when `EndpointSlices` are empty, or ignores UDP/TCP `53` on egress policies. |
| **4. Act, Escalate & Communicate** | Uses `StatefulSet` + `WaitForFirstConsumer`, NodeLocal DNSCache, least-privilege RBAC, and etcd Secret encryption; catches all 4 AI hazards and writes a clear blame-free reply. | Recommends `cluster-admin`, `--privileged` `hostPID` debug pods, committing Base64 Secrets to Git, or DB-coupled Liveness probes. |
