# Lab 19: Container & Image Forensics: OCI Architectures, cgroups v2 OOM Kills, PID 1 `SIGTERM`, Registry Limits, and Distroless Debugging

[All labs](../../README.md#lab-index) · [Worked solutions](answers.md) · [Safety](../../SAFETY.md)

**Printed exercise:** Chapter 19, §19.8, *Container and registry failures*, page 250 (first-edition paperback).

**How to use:** Attempt the four printed tasks first (20–30 minutes); then use the extended artefacts and tasks below for deeper practice. Extended scenarios may add or vary facts; use the numbers and assumptions of the question you are answering. Named fixtures are embedded below unless a download is explicitly linked. Do not treat them as live captures.

**Verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

- **Chapter:** Chapter 19: Containers and Image Fundamentals

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (Parts 1–5 container & registry forensics); optional Part 6 self-contained Python 3 stdlib OCI manifest, Dockerfile security/PID 1 linter, cgroup v2 & registry triage harness tagged `[TESTED-LOCAL]`
- **Estimated Time:** 45–60 minutes
- **Cloud Cost:** `$0` (offline inspection of synthetic OCI manifests, `docker inspect`, `daemon.json`, and registry logs plus self-contained local Python 3 linter; no Docker daemon or cloud account required)
- **Prerequisites:** Read Chapter 19, especially §19.1–§19.6.
- **Synthetic Data Notice:** All image names (`vektor-ingest:2.4`, `vektor-billing`), digests (`sha256:aaa111`/`bbb222`), ticket IDs (`CASE-2026-4110`), hosts, and registry traces are 100% synthetic. Never bake secrets into Dockerfile layers (`ARG`/`ENV`), never mount `/var/run/docker.sock` into untrusted containers, and never run `--privileged` as a debugging shortcut.

---

> **Safety:** All organisations, tokens, incident records and unsafe recommendations are fictional training examples. Do not execute defective code, copied cloud commands, or remediation against real systems. Run only explicitly labelled local tracks in disposable environments.

## Learning Objectives

By completing this lab, you will practise all four levels of the Cloud Support Engineering competency rubric:

1. **Orient and bound:** Separate container faults across Linux namespaces & cgroups v2, OCI Image Indexes & OverlayFS layers, container runtimes (`containerd` Runtime V2 & Podman), cloud registries, bridge DNS, mounts, PID 1 signals, and log drivers.
2. **Collect and verify:** Inspect synthetic `docker inspect`, `docker manifest inspect`, `docker logs`, `docker stats`, and `daemon.json` artefacts without requiring interactive shells inside distroless production images.
3. **Discriminate and isolate:** Diagnose `linux/amd64`-only `exec format error` on AWS Graviton `arm64`, cgroup v2 `OOMKilled: true` exit `137` vs. CPU throttling, shell-form PID 1 `SIGTERM` drops, Docker Hub 6h `429` vs. ECR 12h token expiry vs. Azure ACR `AcrPull` `403`, and unbounded `48 GiB` `json-file` host logs.
4. **Act, escalate, and communicate:** Prescribe multi-platform builds, `--mount=type=secret` multi-stage Dockerfiles, JSON exec form, ECR Pull Through Cache, and `Docker Debug` / `nsenter` while catching flawed AI security shortcuts.

---

## Synthetic Diagnostic Bundle (`CASE-2026-4110`, Vektor Telemetry & Billing API)

Inspect all five synthetic artefacts below and complete Parts 1–5 before opening [worked solutions](answers.md).

### Artefact 1: `exec format error` on AWS Graviton `arm64` (`vektor-ingest:2.4`)

During Vektor's migration to AWS Graviton (`linux/arm64`) EC2 nodes, `vektor-ingest:2.4` crashes immediately on start with `exec /app/ingest: exec format error`. Inspecting its OCI manifest reveals:

```json
{
  "mediaType": "application/vnd.oci.image.index.v1+json",
  "manifests": [
    {
      "digest": "sha256:aaa111",
      "platform": {"os": "linux", "architecture": "amd64"}
    }
  ]
}
```

*(Also compare OverlayFS `overlay2` vs. Docker Engine 29.0+ `containerd` image store, `containerd` Runtime V2 shims / `runc` escape patching, and daemonless rootless Podman v5.5.1 in Part 1.)*

### Artefact 2: Exit Code `137` (`OOMKilled`) & 10-Second `docker stop` Hang (`vektor-billing`)

On existing `amd64` nodes, `vektor-billing` restarts every `25` minutes and drops active HTTP connections during deploys after hanging for `10` seconds on `docker stop`. Redacted `docker inspect` shows:

```json
{
  "State": {
    "Status": "exited",
    "ExitCode": 137,
    "OOMKilled": true
  },
  "Config": {
    "Cmd": ["/bin/sh", "-c", "/app/billing"]
  },
  "HostConfig": {
    "Memory": 536870912,
    "LogConfig": {"Type": "json-file", "Config": {}}
  }
}
```

### Artefact 3: Multi-Cloud Registry Failures (`429`, `401`, `403`)

1. **Docker Hub (`429 toomanyrequests`):** Newly scaled ASG nodes behind a single NAT Gateway fail pulling public base images with `429 Too Many Requests` (`toomanyrequests`).
2. **Amazon ECR (`401 no basic auth credentials`):** A static token generated by `aws ecr get-login-password` and copied into CI `14` hours ago suddenly fails all pulls.
3. **Azure ACR (`403 Forbidden`) & Google Artifact Registry:** Contrast why an AKS Managed Identity hits `403` pulling from ACR (`AcrPull`) and how Google Artifact Registry prevents mutable `:latest` drift and Docker Hub throttling.

### Artefact 4: `100%` Root Disk Full, Bridge DNS & Distroless Debugging

1. A worker node's root disk hit `100%` full overnight even though the container writes zero application files; `du -sh /var/lib/docker/containers/*/*-json.log` shows a single **`48 GiB`** log file!
2. Two containers on the legacy default `bridge` network cannot resolve each other by name (`api` → `db`), while a developer asks whether to switch to `--network=host` and mount sensitive scratch keys via a bind mount instead of `tmpfs`.
3. Production `vektor-billing` uses a minimal **distroless / Docker Hardened Image** containing zero `/bin/sh` or `curl`; how should Support inspect it without rebuilding the image?

### Artefact 5: Flawed AI Container Recommendation (`CASE-2026-4110`)

> *"Fix `CASE-2026-4110` quickly: pass your private NPM token via `ARG NPM_TOKEN` and `ENV NPM_TOKEN=$NPM_TOKEN` in your Dockerfile (just run `rm -f .npmrc` in the next `RUN` layer so the token disappears); run `docker run --privileged -v /var/run/docker.sock:/var/run/docker.sock` to inspect your distroless container; switch all containers to `--network=host` to bypass Docker DNS; and overwrite the mutable `:latest` tag in ECR after adding `bash` to production."*

---

## Part 1: OCI Multi-Platform Images, OverlayFS & Runtimes (Artefact 1)

1. **Isolate `exec format error`:** From Artefact 1's **OCI Image Index**, explain why `vektor-ingest:2.4` failed on Graviton `arm64`, and state the exact `docker buildx` multi-platform publishing fix (OCI Image Spec & Distribution Spec).
2. **Storage & runtime fundamentals (book reference baseline: December 2026):** Explain how **OverlayFS (`overlay2`)** separates read-only image layers from the ephemeral writable layer (and why **Docker Engine 29.0+** defaults to the `containerd` image store), how **`containerd` Runtime V2 shims** isolate running workloads during daemon restarts (and why patching `runc` CVEs matters), and how **Podman v5.5.1** differs (daemonless, `crun`, rootless-by-default).

---

## Part 2: cgroups v2 OOM Kills vs. Throttling & PID 1 `SIGTERM` (Artefact 2)

1. **Exit `137` (`OOMKilled: true`):** Explain how **Linux cgroups v2** (`memory.max` vs. `cpu.max`) separates memory OOM kills (`SIGKILL` / exit `137` with `OOMKilled: true`) from CPU throttling, and state the follow-up staging check (`docker stats` flat plateau vs. steady climb) to distinguish an under-sized `512 MiB` limit from a memory leak.
2. **PID 1 `SIGTERM` drop:** From `Cmd: ["/bin/sh", "-c", "/app/billing"]`, explain why `docker stop` hung for `10` seconds before sending `SIGKILL` and dropping live HTTP requests, and write the exact JSON **exec-form** Dockerfile fix.

---

## Part 3: Multi-Cloud Registry Rate Limits, Auth & Immutability (Artefact 3)

1. **Docker Hub & Amazon ECR:** Explain why shared-NAT ASG nodes hit Docker Hub's **6-hour pull limit** (`429 toomanyrequests`) and why a `14`-hour-old static ECR password failed (`12`-hour ECR token expiry), and specify the clean architectural fix (**Amazon ECR Pull Through Cache** + dynamic IAM Role login + **Image Tag Immutability**).
2. **Azure ACR & Google Artifact Registry:** Explain how to diagnose Azure ACR `403` (`AcrPull` RBAC & `az acr check-health`) and how Google Cloud Artifact Registry's **`--immutable-tags`** and **Remote Repositories** prevent tag mutation and upstream rate limits.

---

## Part 4: Logs, Networking, Storage Mounts & Shell-Less Distroless Debugging (Artefact 4)

1. **Unbounded `json-file` disk exhaustion:** Explain why Docker's default `json-file` driver grew to `48 GiB` and specify the exact `daemon.json` rotation options (`max-size` / `max-file`) plus the shell-free triage commands (`docker logs --tail`, `docker inspect`, `docker stats --no-stream`).
2. **Bridge DNS (`127.0.0.11`), storage mounts & distroless debugging:** Contrast legacy default `bridge` vs. **user-defined bridge** (`127.0.0.11` embedded DNS) vs. `--network=host`; contrast **Volumes**, **Bind Mounts**, and **`tmpfs`** (RAM-only sensitive scratch); and specify safe shell-less debugging methods for distroless images (**`Docker Debug`**, image mounts, and authorised host **`nsenter(1)`** across Linux namespaces).

---

## Part 5: Auditing the Flawed AI Advice & Customer Reply (Artefact 5)

1. Identify **all four** severe security or operational errors inside Artefact 5's AI recommendation.
2. Draft a concise (4–5 sentence) blame-free reply to **Vektor Telemetry & Billing API** for `CASE-2026-4110` addressing the multi-platform OCI Index, cgroup OOM + JSON exec form, ECR Pull Through Cache / dynamic IAM auth, and `json-file` log rotation.

---

## Part 6 (Optional Local Track): Self-Contained Python 3 Stdlib Container Diagnostics & Dockerfile Security Linter (`[TESTED-LOCAL]`)

Run the `$0` offline Python 3 script below (zero external dependencies) to test live: (1) OCI Image Index `arm64` mismatch vs. multi-platform compatibility, (2) Dockerfile linter flagging baked `ARG`/`ENV` secrets and shell-form `CMD` vs. `--mount=type=secret` + JSON exec form, (3) `docker inspect` + `daemon.json` audit catching `OOMKilled: true`, `["/bin/sh", "-c", ...]`, `--privileged`, `/var/run/docker.sock`, `--network=host`, and unbounded `json-file` logs, and (4) Docker Hub `429` / ECR `14 h > 12 h` / ACR `403` triage:

```python
#!/usr/bin/env python3
"""Optional local Python 3 stdlib container diagnostics & Dockerfile security linter ($0, offline).
Uses 100% synthetic OCI Image Index, Dockerfile, docker inspect, daemon.json, and registry telemetry to demonstrate:
  1. OCI Image Index architecture compatibility check (linux/amd64-only failing on linux/arm64 Graviton vs. multi-platform index passing)
  2. Dockerfile security & PID 1 linter: catches baked ARG/ENV secrets, shell-form CMD/ENTRYPOINT SIGTERM trap, and verifies --mount=type=secret + JSON exec form
  3. docker inspect & runtime security audit: isolates cgroup v2 OOMKilled exit 137 vs. CPU throttling, blocks --privileged & /var/run/docker.sock mounts, and flags unbounded json-file logs
  4. Multi-cloud registry auth & pull-limit classifier: AWS ECR 12h token expiry (14h > 12h), Docker Hub 6h shared-NAT 429, and Azure ACR AcrPull 403
"""
import re


def check_oci_platform(image_index: dict, node_os: str, node_arch: str):
    manifests = image_index.get("manifests", [])
    for m in manifests:
        plat = m.get("platform", {})
        if plat.get("os") == node_os and plat.get("architecture") == node_arch:
            return "COMPATIBLE", m["digest"]
    avail = [f"{m['platform']['os']}/{m['platform']['architecture']}" for m in manifests]
    return "EXEC_FORMAT_ERROR", f"Node needs {node_os}/{node_arch}, image only has {avail}"


def lint_dockerfile(dockerfile_text: str):
    findings = []
    for lineno, raw in enumerate(dockerfile_text.splitlines(), 1):
        line = raw.strip()
        if not line or line.startswith("#"):
            continue
        # Check for baked secret patterns in ARG/ENV
        if re.match(r"^(ARG|ENV)\s+.*(TOKEN|SECRET|PASSWORD|KEY)", line, re.I):
            findings.append((lineno, "CRITICAL_BAKED_SECRET", "Never pass secrets via ARG/ENV; use BuildKit --mount=type=secret"))
        # Check for shell-form CMD/ENTRYPOINT (PID 1 SIGTERM drop trap)
        if re.match(r"^(CMD|ENTRYPOINT)\s+[^\[].*", line):
            findings.append((lineno, "HIGH_SHELL_FORM_PID1", "Use JSON exec form so PID 1 receives SIGTERM cleanly"))
    return findings


def audit_container_inspect(inspect_obj: dict, daemon_cfg: dict):
    issues = []
    state = inspect_obj.get("State", {})
    host_cfg = inspect_obj.get("HostConfig", {})
    cfg = inspect_obj.get("Config", {})

    if state.get("ExitCode") == 137 and state.get("OOMKilled") is True:
        issues.append("CGROUP_V2_OOM_KILLED_137")
    elif state.get("ExitCode") == 137 and state.get("OOMKilled") is False:
        issues.append("EXTERNAL_SIGKILL_137")

    cmd = cfg.get("Cmd") or []
    if len(cmd) >= 2 and cmd[0] == "/bin/sh" and cmd[1] == "-c":
        issues.append("SHELL_FORM_PID1_SIGTERM_DROP")

    if host_cfg.get("Privileged") is True:
        issues.append("CRITICAL_PRIVILEGED_CONTAINER")
    for bind in host_cfg.get("Binds", []):
        if "/var/run/docker.sock" in bind:
            issues.append("CRITICAL_DOCKER_SOCK_ROOT_EQUIVALENT")
    if host_cfg.get("NetworkMode") == "host":
        issues.append("WARN_HOST_NETWORK_NO_ISOLATION")

    log_driver = daemon_cfg.get("log-driver", "json-file")
    log_opts = daemon_cfg.get("log-opts", {})
    if log_driver == "json-file" and ("max-size" not in log_opts or "max-file" not in log_opts):
        issues.append("UNBOUNDED_JSON_FILE_LOG_DISK_RISK")

    return issues


def triage_registry_error(registry: str, http_status: int, token_age_hours: float = 0.0, role_assigned: bool = True):
    if registry == "dockerhub" and http_status == 429:
        return "DOCKER_HUB_6H_PULL_LIMIT_USE_PULL_THROUGH_CACHE"
    if registry == "ecr" and http_status == 401 and token_age_hours > 12.0:
        return "ECR_12H_TOKEN_EXPIRED_REFRESH_VIA_IAM"
    if registry == "acr" and http_status == 403 and not role_assigned:
        return "ACR_MISSING_ACRPULL_RBAC_ROLE"
    return "OK"


def main():
    # 1. OCI Image Index check (vektor-ingest:2.4 amd64-only vs. multi-platform)
    amd64_only = {
        "mediaType": "application/vnd.oci.image.index.v1+json",
        "manifests": [{"digest": "sha256:aaa111", "platform": {"os": "linux", "architecture": "amd64"}}],
    }
    multi_arch = {
        "mediaType": "application/vnd.oci.image.index.v1+json",
        "manifests": [
            {"digest": "sha256:aaa111", "platform": {"os": "linux", "architecture": "amd64"}},
            {"digest": "sha256:bbb222", "platform": {"os": "linux", "architecture": "arm64"}},
        ],
    }
    assert check_oci_platform(amd64_only, "linux", "arm64")[0] == "EXEC_FORMAT_ERROR"
    assert check_oci_platform(multi_arch, "linux", "arm64") == ("COMPATIBLE", "sha256:bbb222")

    # 2. Dockerfile security & PID 1 linter
    bad_df = """
    FROM node:22-alpine
    ARG NPM_TOKEN
    ENV NPM_TOKEN=$NPM_TOKEN
    RUN npm ci && rm -f .npmrc
    CMD /app/billing
    """
    bad_findings = {code for _, code, _ in lint_dockerfile(bad_df)}
    assert bad_findings == {"CRITICAL_BAKED_SECRET", "HIGH_SHELL_FORM_PID1"}

    good_df = """
    FROM node:22-alpine AS builder
    RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
    FROM gcr.io/distroless/nodejs22-debian12
    COPY --from=builder /app /app
    ENTRYPOINT ["/app/billing"]
    """
    assert lint_dockerfile(good_df) == []

    # 3. docker inspect & daemon.json audit (reproducing CASE-2026-4110)
    bad_inspect = {
        "State": {"ExitCode": 137, "OOMKilled": True},
        "Config": {"Cmd": ["/bin/sh", "-c", "/app/billing"]},
        "HostConfig": {"Privileged": True, "Binds": ["/var/run/docker.sock:/var/run/docker.sock"], "NetworkMode": "host"},
    }
    bad_daemon = {"log-driver": "json-file", "log-opts": {}}
    issues = set(audit_container_inspect(bad_inspect, bad_daemon))
    assert issues == {
        "CGROUP_V2_OOM_KILLED_137",
        "SHELL_FORM_PID1_SIGTERM_DROP",
        "CRITICAL_PRIVILEGED_CONTAINER",
        "CRITICAL_DOCKER_SOCK_ROOT_EQUIVALENT",
        "WARN_HOST_NETWORK_NO_ISOLATION",
        "UNBOUNDED_JSON_FILE_LOG_DISK_RISK",
    }

    clean_inspect = {
        "State": {"ExitCode": 0, "OOMKilled": False},
        "Config": {"Cmd": ["/app/billing"]},
        "HostConfig": {"Privileged": False, "Binds": [], "NetworkMode": "vektor-bridge"},
    }
    clean_daemon = {"log-driver": "json-file", "log-opts": {"max-size": "50m", "max-file": "5"}}
    assert audit_container_inspect(clean_inspect, clean_daemon) == []

    # 4. Registry auth & pull-limit checks
    assert triage_registry_error("dockerhub", 429) == "DOCKER_HUB_6H_PULL_LIMIT_USE_PULL_THROUGH_CACHE"
    assert triage_registry_error("ecr", 401, token_age_hours=14.0) == "ECR_12H_TOKEN_EXPIRED_REFRESH_VIA_IAM"
    assert triage_registry_error("acr", 403, role_assigned=False) == "ACR_MISSING_ACRPULL_RBAC_ROLE"

    print("CONTAINER_LINT_HARNESS: PASS (OCI arm64, Dockerfile secret/PID1, cgroup OOM/sock/log, ECR/Hub/ACR)")


if __name__ == "__main__":
    main()
```

---

## Part 7: Self-Verification and Cleanup

1. Compare your answers, Dockerfile fixes, registry controls, and customer reply against [worked solutions](answers.md).
2. **Cleanup:** Parts 1–5 are offline `[SYNTHETIC-ARTIFACT]` exercises and Part 6 runs completely in memory with zero external files or network calls; no teardown is required.
