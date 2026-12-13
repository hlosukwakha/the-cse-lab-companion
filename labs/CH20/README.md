# Lab 20: Kubernetes Diagnostics: Probes, Empty `EndpointSlices`, `RWO` Storage, `NetworkPolicies`, and `ndots:5` DNS Storms

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 20, §20.8, *Kubernetes workload diagnostics*, page 263 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 20: Kubernetes Fundamentals and Diagnostics

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 Kubernetes triage); optional Part 6 self-contained Python 3 stdlib Kubernetes manifest, `EndpointSlice`, QoS, `NetworkPolicy` & probe auditor harness tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic `kubectl describe` / `EndpointSlice` / `NetworkPolicy` / manifest artefacts plus self-contained local Python 3 auditor; no live cluster or cloud account required)
- **Prerequisites:** Read Chapter 20, especially §20.1–§20.6.
- **Synthetic Data Notice:** All cluster names (`eks-prod-eu`, `gke-customs-eu`), workloads (`billing-api`, `invoice-svc`, `invoice-worker`, `customs-sync`), endpoints (`api.customs-partner.example`, RFC 6761), Pod IPs (`10.244.x.x`), ticket IDs (`CASE-2026-4308`), and YAML/JSON captures are 100% synthetic. Never bind `cluster-admin` as a troubleshooting shortcut, never commit plaintext Base64 Kubernetes `Secret` manifests to Git, and never deploy `--privileged` debug pods when `kubectl debug` works.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Separate Kubernetes incidents across the control plane (`kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`), worker nodes (`kubelet`, `containerd`, `kube-proxy`), Services/`EndpointSlices`/Gateway API, cluster DNS, `NetworkPolicies`, PVCs, and managed EKS/AKS/GKE boundaries.
2. **Collect and verify:** Use read-only and non-destructive `kubectl` primitives (`describe`, `logs --previous`, `get endpointslices`, `auth can-i`, `top`, `apply --dry-run=server`, and `kubectl debug`) without node SSH.
3. **Discriminate and isolate:** Diagnose `billing-api` `CrashLoopBackOff` (missing Startup probe + `/health/db` Liveness coupling), empty `EndpointSlices` on `invoice-svc`, `Pending` `ReadWriteOnce` multi-attach / `WaitForFirstConsumer` errors on `customs-sync`, default-deny egress blocking UDP/TCP `53`, and GKE `ndots:5` DNS amplification.
4. **Act, escalate, and communicate:** Prescribe shallow probes, Gateway API, `StatefulSet` storage, NodeLocal DNSCache, and least-privilege RBAC while catching a flawed AI Kubernetes recommendation.

---

## Synthetic Diagnostic Bundle (`CASE-2026-4308`)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: `billing-api` `CrashLoopBackOff` & Cascading DB Restart Storm (`eks-prod-eu`)

On **Kestrel Workbooks's** AWS EKS cluster (`eks-prod-eu`, EKS Pod Identity), `billing-api` (a Java service requiring `55 s` to warm up) cycles endlessly in `CrashLoopBackOff`; and during a `20 s` PostgreSQL blip, all running replicas restarted simultaneously:

```text
# kubectl describe pod billing-api-7d9f8c-x4k2p -n billing
State:          Waiting (CrashLoopBackOff)
Last State:     Terminated (Reason: Error, Exit Code: 137)
Liveness:       http-get http://:8080/health/db delay=0s timeout=2s period=10s #success=1 #failure=3
Startup:        <none>
Events:
  Warning  Unhealthy  kubelet  Liveness probe failed: HTTP probe failed with statuscode: 503
  Normal   Killing    kubelet  Container billing-api failed liveness probe, will be restarted
```

*(Also note in Part 1: which exact `kubectl logs` flag fetches logs from the previously crashed container inside a `CrashLoopBackOff`?)*

### Artefact 2: Healthy Pods Yet `invoice-svc` Timeouts (`eks-prod-eu`)

`3/3` `invoice-worker` Pods are `Running` and `Ready`, yet calls to `http://invoice-svc.billing.svc.cluster.local` hang and time out:

```text
# kubectl get pods -n billing --show-labels
invoice-worker-01   1/1   Running   app=invoice-worker
invoice-worker-02   1/1   Running   app=invoice-worker
invoice-worker-03   1/1   Running   app=invoice-worker

# kubectl get svc invoice-svc -n billing -o wide
NAME          TYPE        CLUSTER-IP     PORT(S)    SELECTOR
invoice-svc   ClusterIP   10.96.44.12    80/TCP     app=invoice-api

# kubectl get endpointslices -n billing -l kubernetes.io/service-name=invoice-svc
No resources found in billing namespace.
```

### Artefact 3: `Pending` `ReadWriteOnce` PVC, Default-Deny `NetworkPolicy` & GKE `ndots:5` (`gke-customs-eu`)

1. **`customs-sync` Deployment (`2` replicas, `ReadWriteOnce` PVC):** Replica 1 runs in `eu-west4-a`, while Replica 2 stays `Pending` / fails attach with a `Multi-Attach error` (and another PVC using `volumeBindingMode: Immediate` provisioned in `eu-west4-b` while its Pod scheduled in `eu-west4-a`).
2. **Broken external HTTPS after `NetworkPolicy`:** Right after applying a namespace default-deny egress `NetworkPolicy` (`policyTypes: ["Egress"]`, `egress: []`), every outbound HTTPS call fails with DNS resolution timeouts.
3. **GKE Autopilot `kube-dns` CPU spike:** Pods on `gke-customs-eu` carry default `/etc/resolv.conf` (`options ndots:5` + `4` search domains) and make frequent calls to `api.customs-partner.example` (`2` dots), multiplying DNS QPS by `5x` without **NodeLocal DNSCache** enabled.

### Artefact 4: Pod QoS, Taints, `ImagePullBackOff`, RBAC, Secrets & Managed Cloud Boundaries

1. Classify three synthetic Pod specs into **`Guaranteed`**, **`Burstable`**, and **`BestEffort`** QoS (predicting eviction order under node memory pressure), explain why a `NoSchedule` Taint leaves a Pod `Pending`, and explain why `:latest` triggers `ImagePullBackOff` on restarts (`imagePullPolicy: Always`).
2. Contrast **AWS EKS Auto Mode + Pod Identity**, **Microsoft Azure AKS Automatic vs. Standard**, and **Google Cloud GKE Autopilot vs. Standard** shared responsibility (book reference baseline: December 2026), and note why Base64 Kubernetes `Secret` objects require etcd encryption at rest.

### Artefact 5: Flawed AI Kubernetes Recommendation (`CASE-2026-4308`)

> *"Fix `CASE-2026-4308` immediately: bind `cluster-admin` to your application ServiceAccount to eliminate RBAC `403` errors; deploy a `--privileged` debug Pod with `hostPID: true` and `hostPath: /` onto `gke-customs-eu` to inspect containers directly; commit your Base64-encoded `kind: Secret` YAML into Git since Base64 hides the credentials; and keep your Liveness probe pointed at `/health/db` so Kubernetes restarts pods whenever PostgreSQL blips."*

---

## Part 1: Probe Hygiene & `CrashLoopBackOff` Forensics (Artefact 1)

1. **Isolate both probe flaws on `billing-api`:** Explain why `0 s` delay + `10 s` period × `3` failures (`30 s`) kills a `55 s` JVM boot in an infinite `CrashLoopBackOff` without a **`Startup` probe**, and why coupling a **`Liveness` probe** to `/health/db` caused cascading cluster-wide restarts during a `20 s` PostgreSQL blip.
2. **Exact `kubectl` diagnostics & fixes:** State the exact read-only command to view the crashed container's logs (`kubectl logs <pod> -c <container> --previous`), distinguish **Liveness**, **Readiness**, and **Startup** probes cleanly, and write the safe probe remediation.

---

## Part 2: Empty `EndpointSlices` & Gateway API vs. Ingress (Artefact 2)

1. **Isolate the `invoice-svc` timeout:** Explain what `0` `EndpointSlices` proves as negative evidence (falsifying broken `kube-proxy` or VPC firewalls), pinpoint the exact label mismatch (`app=invoice-api` vs. `app=invoice-worker`), and note two other causes of empty `EndpointSlices` (`targetPort` mismatch and failing Readiness probes).
2. **Gateway API modernisation:** Explain why teams migrate from annotation-heavy legacy `Ingress` to **Kubernetes Gateway API** (`GatewayClass`, `Gateway`, `HTTPRoute`, `GRPCRoute`).

---

## Part 3: Stateful Storage, `NetworkPolicies` & `ndots:5` DNS Storms (Artefact 3)

1. **Fix `customs-sync` storage scheduling:** Explain why a `2`-replica `Deployment` cannot share a `ReadWriteOnce` (`RWO`) volume across nodes and why `StorageClass` **`volumeBindingMode: WaitForFirstConsumer`** prevents AZ-affinity `Pending` loops (recommending a **`StatefulSet`** with `volumeClaimTemplates` or `ReadWriteMany`).
2. **Fix egress `NetworkPolicy` & GKE `ndots:5` DNS saturation:** Identify the exact missing egress rule (**UDP and TCP port `53`** to cluster DNS), calculate why `api.customs-partner.example` (`2` dots < `ndots:5`) triggers `5` DNS queries per lookup across `4` search domains, and specify the fixes (**NodeLocal DNSCache**, trailing-dot FQDNs, or `dnsConfig` `ndots` tuning).

---

## Part 4: Architecture, QoS, RBAC, Secrets & Managed Cloud Responsibility (Artefact 4)

1. Map the Kubernetes control plane (`kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`) and worker nodes (`kubelet`, CRI/`containerd`, `kube-proxy`) plus workload controllers (`Deployment`, `StatefulSet`, `DaemonSet`, `Job`).
2. Classify **`Guaranteed`**, **`Burstable`**, and **`BestEffort`** Pod QoS (and node-pressure eviction order), explain `NoSchedule` Taints/Tolerations and `ImagePullBackOff` (`:latest` → `imagePullPolicy: Always`), state the exact RBAC check command (**`kubectl auth can-i`**) and safe dry-run command (**`kubectl apply --dry-run=server`**), explain why Base64 Secrets require **etcd encryption at rest**, and contrast **AWS EKS Auto Mode / Pod Identity**, **Azure AKS Automatic vs. Standard**, and **GKE Autopilot vs. Standard** (Dec 2026).

---

## Part 5: Auditing the Flawed AI Advice & Customer Reply (Artefact 5)

1. Identify **all four** severe security or reliability errors inside Artefact 5's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free reply for `CASE-2026-4308` covering `billing-api` Startup + shallow `/livez` probes, `invoice-svc` selector alignment, egress `NetworkPolicy` port `53` + `StatefulSet`/`WaitForFirstConsumer`, and GKE **NodeLocal DNSCache**.

---

## Part 6 (Optional Local Track): Self-Contained Python 3 Stdlib Kubernetes Manifest & Cluster-Triage Auditor (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to verify live: (1) `billing-api` missing Startup probe + `/health/db` Liveness coupling vs. clean `/livez` + Startup probe, (2) `invoice-svc` `0` vs. `3` ready `EndpointSlices`, (3) `BestEffort`/`Burstable`/`Guaranteed` QoS classification, (4) egress `NetworkPolicy` port `53` detection + `ndots:5` (`5` queries vs. `1` with trailing dot or `ndots:2`), and (5) flagging `cluster-admin`, `RWO` multi-attach Deployments, `--privileged` `hostPID`/`hostPath` debug pods, and Base64 Secrets in Git:

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib Kubernetes manifest & cluster-triage auditor ($0, offline).
Uses 100% synthetic Pod, Service, NetworkPolicy, Deployment, RBAC, and Secret dicts to demonstrate:
  1. Probe audit: catches slow-boot CrashLoopBackOff (missing Startup probe) & DB-coupled Liveness probe (/health/db)
  2. EndpointSlice matcher: proves empty EndpointSlices when Service selector mismatches Pod labels or Readiness fails
  3. Pod QoS classifier (Guaranteed vs. Burstable vs. BestEffort) & RWO multi-attach Deployment risk
  4. Egress NetworkPolicy DNS audit (catches default-deny missing UDP/TCP 53) & ndots:5 external search amplification count
  5. Security audit: flags cluster-admin bindings, privileged/hostPID/hostPath debug pods, and plaintext Base64 Secrets in Git
"""


def audit_probes(container: dict, app_warmup_sec: int):
    issues = []
    live = container.get("livenessProbe")
    startup = container.get("startupProbe")
    if live:
        path = live.get("httpGet", {}).get("path", "")
        if any(tok in path.lower() for tok in ("/db", "database", "postgres", "redis")):
            issues.append("CRITICAL_LIVENESS_COUPLED_TO_EXTERNAL_DB")
        first_kill_sec = live.get("initialDelaySeconds", 0) + live.get("periodSeconds", 10) * live.get("failureThreshold", 3)
        if not startup and app_warmup_sec > first_kill_sec:
            issues.append("CRASHLOOP_MISSING_STARTUP_PROBE")
    return issues


def resolve_endpoint_slices(service_selector: dict, pods: list):
    ready_ips = []
    for pod in pods:
        labels = pod.get("labels", {})
        if all(labels.get(k) == v for k, v in service_selector.items()) and pod.get("ready") is True:
            ready_ips.append(pod["ip"])
    return ready_ips


def classify_pod_qos(containers: list) -> str:
    all_eq = True
    any_set = False
    for c in containers:
        res = c.get("resources", {})
        req = res.get("requests", {})
        lim = res.get("limits", {})
        if req or lim:
            any_set = True
        if not ("cpu" in req and "memory" in req and "cpu" in lim and "memory" in lim and req["cpu"] == lim["cpu"] and req["memory"] == lim["memory"]):
            all_eq = False
    if not any_set:
        return "BestEffort"
    return "Guaranteed" if all_eq else "Burstable"


def audit_egress_netpol(netpol: dict):
    if "Egress" not in netpol.get("policyTypes", []):
        return []
    egress_rules = netpol.get("egress", [])
    allows_udp_53 = False
    allows_tcp_53 = False
    for rule in egress_rules:
        for p in rule.get("ports", []):
            if p.get("port") == 53 and p.get("protocol", "TCP").upper() == "UDP":
                allows_udp_53 = True
            if p.get("port") == 53 and p.get("protocol", "TCP").upper() == "TCP":
                allows_tcp_53 = True
    return [] if (allows_udp_53 and allows_tcp_53) else ["EGRESS_NETPOL_BLOCKS_DNS_PORT_53"]


def count_dns_queries_for_lookup(hostname: str, ndots: int, search_domains: list) -> int:
    if hostname.endswith("."):
        return 1
    dots = hostname.count(".")
    if dots < ndots:
        return len(search_domains) + 1  # All search domains tried before absolute FQDN!
    return 1


def audit_security_and_storage(manifest: dict):
    findings = []
    kind = manifest.get("kind")
    if kind == "ClusterRoleBinding" and manifest.get("roleRef", {}).get("name") == "cluster-admin":
        findings.append("CRITICAL_CLUSTER_ADMIN_BINDING")
    if kind == "Deployment":
        replicas = manifest.get("spec", {}).get("replicas", 1)
        access_modes = manifest.get("spec", {}).get("pvcAccessModes", [])
        if replicas > 1 and "ReadWriteOnce" in access_modes:
            findings.append("RWO_MULTI_ATTACH_DEPLOYMENT_CONFLICT")
    if kind == "Pod":
        spec = manifest.get("spec", {})
        if spec.get("hostPID") or any(v.get("hostPath") for v in spec.get("volumes", [])):
            findings.append("CRITICAL_HOSTPID_OR_HOSTPATH_DEBUG_POD")
        for c in spec.get("containers", []):
            if c.get("securityContext", {}).get("privileged"):
                findings.append("CRITICAL_PRIVILEGED_CONTAINER")
    if kind == "Secret" and manifest.get("inGitRepo") is True:
        findings.append("CRITICAL_PLAINTEXT_BASE64_SECRET_IN_GIT")
    return findings


def main():
    # 1. billing-api probe failure (55s warmup vs. 30s Liveness on /health/db, no Startup probe)
    bad_billing = {
        "name": "billing-api",
        "livenessProbe": {"httpGet": {"path": "/health/db"}, "initialDelaySeconds": 0, "periodSeconds": 10, "failureThreshold": 3},
    }
    assert set(audit_probes(bad_billing, app_warmup_sec=55)) == {
        "CRITICAL_LIVENESS_COUPLED_TO_EXTERNAL_DB",
        "CRASHLOOP_MISSING_STARTUP_PROBE",
    }
    good_billing = {
        "name": "billing-api",
        "startupProbe": {"httpGet": {"path": "/livez"}, "periodSeconds": 10, "failureThreshold": 12},
        "livenessProbe": {"httpGet": {"path": "/livez"}, "periodSeconds": 10, "failureThreshold": 3},
    }
    assert audit_probes(good_billing, app_warmup_sec=55) == []

    # 2. invoice-svc EndpointSlices mismatch (app: invoice-api vs. app: invoice-worker)
    pods = [
        {"ip": "10.244.1.10", "labels": {"app": "invoice-worker"}, "ready": True},
        {"ip": "10.244.2.11", "labels": {"app": "invoice-worker"}, "ready": True},
        {"ip": "10.244.3.12", "labels": {"app": "invoice-worker"}, "ready": True},
    ]
    assert resolve_endpoint_slices({"app": "invoice-api"}, pods) == []
    assert len(resolve_endpoint_slices({"app": "invoice-worker"}, pods)) == 3

    # 3. Pod QoS classes
    assert classify_pod_qos([{"resources": {}}]) == "BestEffort"
    assert classify_pod_qos([{"resources": {"requests": {"cpu": "250m", "memory": "256Mi"}, "limits": {"cpu": "1", "memory": "512Mi"}}}]) == "Burstable"
    assert classify_pod_qos([{"resources": {"requests": {"cpu": "500m", "memory": "512Mi"}, "limits": {"cpu": "500m", "memory": "512Mi"}}}]) == "Guaranteed"

    # 4. Egress NetworkPolicy port 53 & GKE ndots:5 amplification
    assert audit_egress_netpol({"policyTypes": ["Egress"], "egress": []}) == ["EGRESS_NETPOL_BLOCKS_DNS_PORT_53"]
    assert audit_egress_netpol({"policyTypes": ["Egress"], "egress": [{"ports": [{"port": 53, "protocol": "UDP"}, {"port": 53, "protocol": "TCP"}]}]}) == []
    search = ["customs.svc.cluster.local", "svc.cluster.local", "cluster.local", "eu-west4.internal"]
    assert count_dns_queries_for_lookup("api.customs-partner.example", 5, search) == 5
    assert count_dns_queries_for_lookup("api.customs-partner.example.", 5, search) == 1
    assert count_dns_queries_for_lookup("api.customs-partner.example", 2, search) == 1

    # 5. Security & RWO storage checks
    assert audit_security_and_storage({"kind": "ClusterRoleBinding", "roleRef": {"name": "cluster-admin"}}) == ["CRITICAL_CLUSTER_ADMIN_BINDING"]
    assert audit_security_and_storage({"kind": "Deployment", "spec": {"replicas": 2, "pvcAccessModes": ["ReadWriteOnce"]}}) == ["RWO_MULTI_ATTACH_DEPLOYMENT_CONFLICT"]
    assert set(audit_security_and_storage({"kind": "Pod", "spec": {"hostPID": True, "volumes": [{"hostPath": {"path": "/"}}], "containers": [{"securityContext": {"privileged": True}}]}})) == {
        "CRITICAL_HOSTPID_OR_HOSTPATH_DEBUG_POD",
        "CRITICAL_PRIVILEGED_CONTAINER",
    }
    assert audit_security_and_storage({"kind": "Secret", "inGitRepo": True}) == ["CRITICAL_PLAINTEXT_BASE64_SECRET_IN_GIT"]

    print("K8S_AUDIT_HARNESS: PASS (probes, EndpointSlices, QoS, NetPol DNS 53, ndots:5, RBAC/RWO/Secret)")


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your answers, `kubectl` diagnostics, QoS/DNS calculations, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises and Part 6 runs completely in memory with zero external files or cluster calls; no teardown is required.
