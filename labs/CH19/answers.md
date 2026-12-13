# Lab 19 Answer Key & Rubric: OCI Images, cgroups v2, PID 1 Signals, Registries, and Container Security

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 19, §19.8, *Container and registry failures*, page 250.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Inspect OCI index platform entries and node architecture; build/push an amd64+arm64 index in staging and verify each platform's actual image execution.
2. Exit 137 alone is ambiguous, but OOMKilled=true plus memory events/limits supports OOM; compare cpu.stat and memory trends under bounded staging load.
3. PID 1 shell may fail to forward SIGTERM. Use JSON exec-form entrypoint or a suitable init and test graceful termination before rollout.
4. 429 indicates a quota/rate-limit response; inspect registry-specific headers and credentials for 401/403/expiry. Use authorised pull-through caching and short-lived credential renewal where applicable.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 19: Containers and Image Fundamentals

- **Validation Tag:** `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; optional Part 6 Python 3 container linter/triage harness `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: OCI Multi-Platform Images, OverlayFS & Runtimes (Artefact 1)

1. **Root cause of `exec format error` (`vektor-ingest:2.4`):** The **OCI Image Index** (`application/vnd.oci.image.index.v1+json`) contains only a `linux/amd64` manifest (`sha256:aaa111`); running an `amd64` binary on an AWS Graviton `linux/arm64` CPU fails immediately with `exec format error` [[356](../../REFERENCES.md#reference-356), [352](../../REFERENCES.md#reference-352)]. Rebuild and push a multi-platform OCI Image Index (`docker buildx build --platform linux/amd64,linux/arm64 --push ...`) over the OCI Distribution API so both architectures pull their matching digest cleanly [[352](../../REFERENCES.md#reference-352), [357](../../REFERENCES.md#reference-357)].
2. **Storage & runtime fundamentals (book reference baseline: December 2026):**
   - **OverlayFS (`overlay2`) & Docker Engine 29.0+:** Stacks read-only image layers beneath a thin ephemeral writable layer (destroyed when the container is removed); Docker Engine 29.0+ defaults to the **`containerd` image store** for native multi-platform OCI indexes [[354](../../REFERENCES.md#reference-354)].
   - **`containerd` Runtime V2 & Podman v5.5.1:** `containerd` Runtime V2 shims keep running containers alive across `containerd` daemon restarts while highlighting why patching `runc` against container-escape CVEs is critical [[351](../../REFERENCES.md#reference-351)]; **Podman v5.5.1** runs daemonless (`crun`), rootless-by-default without a single privileged daemon socket [[355](../../REFERENCES.md#reference-355)].

---

## Part 2: Worked Solutions: cgroups v2 OOM Kills & PID 1 `SIGTERM` (Artefact 2)

1. **cgroups v2 `OOMKilled: true` (exit `137`):** **Linux cgroups v2** separates CPU throttling (`cpu.max`, slows execution without killing) from hard memory ceilings (`memory.max`, triggers kernel OOM killer `SIGKILL`, observed as exit `137` with `OOMKilled: true` against `536870912` bytes / `512 MiB`) [[350](../../REFERENCES.md#reference-350), [353](../../REFERENCES.md#reference-353)]. Track `docker stats` over `60` minutes on staging (flat plateau = under-sized limit; continuous upward climb = memory leak) before sizing `memory.max` permanently [[368](../../REFERENCES.md#reference-368)].
2. **Shell-form PID 1 `SIGTERM` drop:** `Cmd: ["/bin/sh", "-c", "/app/billing"]` proves the Dockerfile used **shell form**, placing `/bin/sh` at PID 1; `/bin/sh` does not forward `SIGTERM` during `docker stop`, causing a `10`-second hang followed by `SIGKILL` [[367](../../REFERENCES.md#reference-367)]. **Fix:** Switch to JSON **exec form** (`ENTRYPOINT ["/app/billing"]`) so `/app/billing` runs directly as PID 1 and handles `SIGTERM` gracefully [[367](../../REFERENCES.md#reference-367)].

---

## Part 3: Worked Solutions: Multi-Cloud Registries (Artefact 3)

1. **Docker Hub `429` & Amazon ECR `401`:**
   - **Docker Hub:** Shared NAT Gateway IPs quickly exhaust Docker Hub's **6-hour unauthenticated pull limit**, returning `429 toomanyrequests` [[360](../../REFERENCES.md#reference-360)].
   - **Amazon ECR:** Tokens from `aws ecr get-login-password` expire after **`12` hours**, so a `14`-hour-old static token fails with `401` [[361](../../REFERENCES.md#reference-361)].
   - **Clean fix:** Configure an **Amazon ECR Pull Through Cache** (note 24-hour upstream cache check semantics) to cache Docker Hub images privately, enable **Image Tag Immutability**, and refresh ECR auth dynamically via IAM Role [[361](../../REFERENCES.md#reference-361), [360](../../REFERENCES.md#reference-360)].
2. **Azure ACR & Google Cloud Artifact Registry:**
   - **Azure ACR (`403`):** Assign the **`AcrPull`** RBAC role to the AKS/workload Managed Identity (avoiding admin passwords) and verify with `az acr check-health` [[362](../../REFERENCES.md#reference-362)].
   - **Google Cloud Artifact Registry:** Enable **`--immutable-tags`** to prevent mutable tag overwrites and configure **Remote Repositories** to cache Docker Hub pulls internally [[363](../../REFERENCES.md#reference-363)].

---

## Part 4: Worked Solutions: Logs, Networking, Mounts & Distroless Debugging (Artefact 4)

1. **Unbounded `json-file` logs (`48 GiB`):** Docker's default `json-file` driver has no default size limit; configure `daemon.json` with `"log-driver": "json-file"` and `"log-opts": {"max-size": "50m", "max-file": "5"}`, and inspect containers remotely via `docker logs --tail`, `docker inspect`, and `docker stats --no-stream` [[368](../../REFERENCES.md#reference-368)].
2. **Bridge DNS, mounts & distroless debugging:**
   - **Networking:** Legacy default `bridge` lacks automatic container-name DNS; attach `api` and `db` to a **user-defined bridge network** (which provides embedded DNS at **`127.0.0.11`**) rather than `--network=host` (which removes network isolation and causes port collisions) [[365](../../REFERENCES.md#reference-365)].
   - **Storage mounts:** Use **Volumes** for persistent application data, **Bind Mounts** for explicit host config files (watching UID/GID ownership), and **`tmpfs`** for sensitive ephemeral scratch keys kept strictly in RAM [[366](../../REFERENCES.md#reference-366)].
   - **Distroless shell-less debugging:** Keep production images minimal/distroless without adding `bash`/`curl`; debug using **`Docker Debug`**, image mounts, or authorised host **`nsenter(1)`** into the process's Linux namespaces (`pid`/`net`/`mnt`) [[359](../../REFERENCES.md#reference-359), [349](../../REFERENCES.md#reference-349)].

---

## Part 5: Worked Solutions: AI Audit & Customer Reply (Artefact 5)

### 1. Four Severe Flaws Caught in Artefact 5

1. **Leaks secrets permanently into image layers:** `ARG`/`ENV` secrets stay readable inside earlier immutable OverlayFS layers even if deleted in a later `RUN` step; use multi-stage builds and BuildKit **`--mount=type=secret`** [[358](../../REFERENCES.md#reference-358), [354](../../REFERENCES.md#reference-354)].
2. **Grants full host root takeover:** Both `--privileged` and mounting `/var/run/docker.sock` break container isolation completely (full host root equivalence); prefer rootless execution and **`Docker Debug`** / host `nsenter` [[364](../../REFERENCES.md#reference-364), [359](../../REFERENCES.md#reference-359), [349](../../REFERENCES.md#reference-349)].
3. **Destroys network isolation:** `--network=host` exposes all host ports and bypasses user-defined bridge `127.0.0.11` DNS [[365](../../REFERENCES.md#reference-365)].
4. **Breaks immutability & widens attack surface:** Overwriting mutable `:latest` tags defeats reproducible rollbacks (use immutable tags) and baking `bash` into distroless production images reintroduces unnecessary shell binaries [[361](../../REFERENCES.md#reference-361), [359](../../REFERENCES.md#reference-359)].

### 2. Model Customer Reply (`CASE-2026-4110`)

> *"Hi Vektor team: we isolated all four container issues in `CASE-2026-4110` from your redacted `docker inspect`, manifest, and registry logs. First, `vektor-ingest:2.4` failed with `exec format error` on Graviton because its OCI Image Index contains only `linux/amd64`; publishing a multi-platform build (`linux/amd64,linux/arm64`) with immutable ECR tags will run cleanly on both architectures. Second, `vektor-billing` hit `OOMKilled: true` (exit `137`) against its `512 MiB` cgroup limit and used shell form (`["/bin/sh", "-c", ...]`), which stopped `SIGTERM` from reaching the app during `docker stop`; switching to JSON exec form (`ENTRYPOINT ["/app/billing"]`) restores clean shutdown immediately while we profile memory in staging. Third, Docker Hub's `429` (`toomanyrequests`) came from shared-NAT 6-hour pull limits and ECR's `401` came from a `14`-hour-old static token (ECR tokens expire after `12` hours); enabling an ECR Pull Through Cache and refreshing ECR tokens dynamically via IAM Role resolves both cleanly. Finally, adding `max-size`/`max-file` rotation to Docker's `json-file` driver in `daemon.json` prevents container logs from exhausting host disks."*

---

## Part 6: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Accurately distinguishes Linux namespaces vs. cgroups v2, OverlayFS layers vs. volumes/`tmpfs`, `containerd` vs. Podman, and Docker Hub/ECR/ACR/Artifact Registry semantics. | Treats containers as mini-VMs or assumes deleting a file in a later `RUN` layer removes a baked secret. |
| **2. Collect & Verify** | Reads `docker inspect` (`ExitCode`/`OOMKilled`/`Cmd`/`LogConfig`), `docker manifest inspect`, `docker logs --tail`, and `docker stats` without shells inside distroless images; runs Part 6 linter PASS. | Rebuilds production distroless images with `bash` & `curl` just to inspect runtime state. |
| **3. Discriminate & Isolate** | Proves `linux/amd64`-only `exec format error`, cgroup v2 OOM vs. CPU throttle, shell-form PID 1 `SIGTERM` drop, ECR `14 h > 12 h` expiry, Docker Hub 6h NAT `429`, and `48 GiB` unbounded `json-file` logs. | Assumes exit `137` always means OOM without checking `OOMKilled` or blames Graviton hardware for `exec format error`. |
| **4. Act, Escalate & Communicate** | Uses `--mount=type=secret`, JSON exec form, user-defined bridge `127.0.0.11`, ECR Pull Through Cache, and `Docker Debug`/`nsenter`; rejects all 4 AI security hazards cleanly. | Recommends `--privileged`, mounting `/var/run/docker.sock`, baking `ARG`/`ENV` secrets, or `--network=host`. |
