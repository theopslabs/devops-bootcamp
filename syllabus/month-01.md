# Month 1 Engineering Handbook: Linux Kernel & Container Internals

- **Target Stack:** Docker Engine `v29+`, `containerd` `v2.x`, `containerd-shim-runc-v2`, `runc`, BuildKit, `gcr.io/distroless/static-debian12:nonroot`, `hadolint` `v2.12+`, `trivy` `v0.58+`
- **Mandatory Deliverable:** [ADR-001: Container Runtime, Base Image Selection & Security Baseline](../docs/adr/001-container-runtime-and-base-image.md)
- **Version Matrix:** [Technology Stack & Version-Lock Specifications](../docs/reference/tech-stack-specs.md)

---

## Section 1: System Internals & First Principles

### 1.1 The Linux Process Isolation Architecture

The Linux kernel has no native `container` struct in `task_struct`. Every running container is a standard Linux thread group (`task_struct`) whose kernel-level visibility, resource accounting, filesystem root, and syscall surface are constrained by five orthogonal kernel mechanisms:

1. **Namespaces (`nsproxy` in `task_struct`):** Wrap global kernel resources (PID tables, routing tables, mount trees, IPC identifiers, UID/GID mappings, hostnames) so a process tree observes an isolated slice of the machine. Created via `clone(2)` flags or `unshare(2)`, and joined dynamically via `setns(2)`.
2. **Control Groups v2 (`cgroups`):** A single unified kernel hierarchy mounted at `/sys/fs/cgroup` that meters CPU bandwidth (CFS), physical memory + page cache + swap, block I/O, and forkable PIDs, while exposing **Pressure Stall Information (PSI)** to quantify contention before OOMs occur.
3. **OverlayFS + `pivot_root(2)`:** A union filesystem stacking immutable read-only image layers (`lowerdir`) beneath a per-container copy-on-write layer (`upperdir`), followed by `pivot_root(2)` (not `chroot(2)`, which can be escaped via open directory file descriptors) to swap `/` and unmount the old host root.
4. **Linux Capabilities:** Decompose monolithic `UID 0` root power into ~41 discrete privilege bits (`CAP_NET_RAW`, `CAP_SYS_ADMIN`, `CAP_NET_BIND_SERVICE`), tracked in `cred->cap_effective`, `cap_permitted`, and `cap_inheritable`/`cap_bounding`.
5. **`seccomp-bpf`:** An extended Berkeley Packet Filter program attached to a process via `prctl(PR_SET_SECCOMP, SECCOMP_MODE_FILTER)` that inspects syscall numbers and register arguments on every kernel entry, returning `EPERM` or `SIGSYS` for dangerous syscalls (`kexec_load`, `init_module`, `bpf`, `ptrace`).

### 1.2 OCI Runtime Stack & Process Lifecycle (`containerd` -> `shim` -> `runc`)

When Docker Engine `v29+` launches a container, responsibility flows across four decoupled boundaries so daemon upgrades never terminate live production workloads:

```mermaid
sequenceDiagram
  participant CLI as Docker CLI / Compose
  participant DOCKERD as dockerd (API & Bridge Net)
  participant CD as containerd (Image & Snapshotter)
  participant SHIM as containerd-shim-runc-v2
  participant RUNC as runc (OCI Runtime)
  participant KERNEL as Linux Kernel

  CLI->>DOCKERD: POST /containers/create & start
  DOCKERD->>CD: gRPC CreateContainer + StartTask
  CD->>CD: Mount OverlayFS (lowerdir + upperdir -> merged)
  CD->>SHIM: Fork per-container shim (PR_SET_CHILD_SUBREAPER)
  SHIM->>RUNC: runc create / start (reads OCI config.json)
  RUNC->>KERNEL: clone(CLONE_NEW*) + write cgroup.procs + pivot_root + seccomp
  RUNC->>KERNEL: execve("/health-api")
  Note over RUNC: runc EXITS immediately after execve!
  SHIM-->>KERNEL: Remains parent holding stdio FIFOs & waitpid() exit code
```

```text
Host Process Hierarchy (Observed via `ps -ef --forest`)
systemd (PID 1)
 ├── dockerd
 ├── containerd
 └── containerd-shim-runc-v2 -namespace moby -id 8f3a...
      └── /health-api   <-- Host PID 41820 | Container Namespace PID 1
```

Understanding why `runc` exits is essential: `runc` is a transient CLI tool that configures kernel namespaces, cgroups, and LSM/seccomp hooks from the OCI `config.json` bundle, performs `execve(2)` into your binary, and terminates. `containerd-shim-runc-v2` stays resident as a lightweight subreaper holding the container's `stdin`/`stdout`/`stderr` pipes and exit status. Consequently, you can restart `dockerd` or `containerd` during host patching (`live-restore`) without dropping a single running container.

---

## Section 2: Weekly Deep-Dive Chapters (Weeks 1–4)

### Week 1: `clone()` / `unshare()` / `setns()`, Namespaces & Cgroups v2 (CFS, Memory, PSI)

#### 2.1 Syscall Mechanics of Namespaces

Every process holds `/proc/<pid>/ns/{mnt,uts,ipc,pid,pid_for_children,net,user,cgroup,time}` symbolic links whose inode numbers identify the exact namespace instance:

- **`clone(flags, ...)`:** Creates a new child process inside new namespaces specified by `CLONE_NEW*` bitmasks (`CLONE_NEWPID | CLONE_NEWNET | CLONE_NEWNS | CLONE_NEWUTS | CLONE_NEWIPC | CLONE_NEWUSER | CLONE_NEWCGROUP`).
- **`unshare(flags)`:** Detaches the *calling* process from shared namespaces. Note that `unshare(CLONE_NEWPID)` does **not** move the caller into the new PID namespace—only its **children** enter the new PID namespace (`pid_for_children`), which is why `unshare --pid --fork` must fork a child to become `PID 1`.
- **`setns(fd, nstype)`:** Attaches the calling process to an existing namespace opened via `/proc/<target_pid>/ns/<type>`. This is the exact syscall powering `docker exec`, `nsenter`, and `kubectl debug --target`.

| Namespace | Kernel Isolation Scope | Subtle Production Edge Case |
| :--- | :--- | :--- |
| **`PID`** | Independent PID numbering starting at `1` | Container `PID 1` ignores unhandled `SIGTERM`/`SIGINT` and must reap orphaned zombie children (`waitpid`) |
| **`NET`** | Separate `lo`, `veth`, routing table, `iptables`/`nftables`, sockets | Sharing `network_mode: host` disables `CLONE_NEWNET`, exposing host loopback sockets (`127.0.0.1`) to container code |
| **`MNT`** | Private VFS mount table | Requires `MS_PRIVATE` / `MS_SLAVE` propagation flags so container mounts do not leak onto the host |
| **`USER`** | Maps container `UID 0..65535` to unprivileged host `UID 100000+` via `/proc/<pid>/uid_map` | Writing `uid_map` requires `CAP_SETUID` on parent userns or `newuidmap` suid helper |

#### 2.2 Cgroups v2 Mathematical Mechanics (CFS Quota, Memory & PSI)

Linux cgroups v2 mounts a single unified tree at `/sys/fs/cgroup`. Three controllers govern container stability:

1. **CPU Bandwidth Control (`cpu.max` -> CFS Quota Math):**
   Written as `$MAX $PERIOD` in microseconds (default period `100000` us = `100 ms`).
   - Example: `50000 100000` grants **50 ms** of CPU time every **100 ms** (`0.5` vCPU).
   - **Burst & Multi-Thread Trap:** If a Go or JVM process runs 4 runnable threads simultaneously, all 4 threads burn `50 ms` of wall-clock quota in just **`12.5 ms`** (`4 * 12.5 ms = 50 ms`)! The kernel CFS bandwidth controller then **throttles all threads for the remaining `87.5 ms`** until the next `100 ms` period begins—causing 80–90 ms `p99` request tail-latency spikes even though `top` reports average CPU at 50%.
   - **Burst Allowance (`cpu.max.burst`):** Allows accumulating unused quota across quiet periods to absorb short spikes without throttling.
   - **Proportional Weight (`cpu.weight`):** Range `1..10000` (default `100`), governing relative CPU time *only* when the host CPU is contended.

2. **Memory Accounting (`memory.high` vs. `memory.max` vs. `memory.oom.group`):**
   - `memory.current` includes **anonymous RSS** (heap/stack) **plus** **kernel page cache** attributed to files read/written by the cgroup.
   - **`memory.high` (Soft Throttle):** When `memory.current > memory.high`, the kernel stalls allocating threads and runs synchronous direct memory reclaim (`kswapd`/reclaim), slowing the app cleanly without killing it.
   - **`memory.max` (Hard Ceiling):** When `memory.current` hits `memory.max` and reclaim cannot free pages, the kernel invokes the **cgroup OOM-killer**, sending `SIGKILL` (exit code `137`) to the highest-scoring process inside that cgroup. Setting `memory.oom.group = 1` kills the *entire* cgroup atomically so a multi-process container is never left half-dead.

3. **Pressure Stall Information (`cpu.pressure`, `memory.pressure`, `io.pressure`):**
   PSI exposes exact percentages of wall-clock time tasks stalled waiting for a resource over `10s`, `60s`, and `300s` windows:
   - `some avg10=...`: Percentage of time *at least one* runnable task was stalled.
   - `full avg10=...`: Percentage of time *all* non-idle tasks were stalled simultaneously (zero forward progress!). Rising `memory.pressure` `full` values predict an imminent OOM kill minutes before `memory.max` is breached.

#### 2.3 Low-Level Inspection & Debugging Lab (Week 1)

```bash
# 1. Confirm unified cgroups v2 is active (must print "cgroup2fs")
stat -fc %T /sys/fs/cgroup

# 2. Trace exact clone/unshare/setns/execve syscalls made by unshare(1)
strace -f -e trace=clone,clone3,unshare,setns,execve,prctl \
  unshare --pid --fork --mount-proc --uts hostname

# 3. Inspect a running container's namespaces, cgroup v2 path, CFS throttling, and PSI pressure
PID=$(docker inspect --format '{{.State.Pid}}' <container>)
ls -l "/proc/${PID}/ns"
CGRP=$(awk -F: '{print $3}' "/proc/${PID}/cgroup")
cat "/sys/fs/cgroup${CGRP}/cpu.stat"
cat "/sys/fs/cgroup${CGRP}/memory.pressure"
cat "/sys/fs/cgroup${CGRP}/memory.events"

# 4. Enter a container's network namespace directly without docker exec (works on distroless!)
nsenter --target "${PID}" --net ss -tulpen
```

---

### Week 2: OverlayFS Internals, Whiteouts & OCI Runtime Spec (`config.json`)

#### 2.1 OverlayFS Data Structures & Kernel Mechanics

When `containerd` pulls an OCI image, each layer is unpacked into content-addressed directories under `/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/`. The kernel mounts an `overlay` filesystem uniting four paths:

```text
mount -t overlay overlay \
  -o lowerdir=/snaps/3/fs:/snaps/2/fs:/snaps/1/fs,upperdir=/snaps/4/fs,workdir=/snaps/4/work \
  /var/lib/containerd/.../rootfs
```

- **Directory Merging & Page-Cache Sharing:** Identical directories across multiple `lowerdir` layers are merged at lookup time (`dentry` cache). Because `lowerdir` inodes are strictly immutable, 50 containers running the same binary share **one copy** of the binary's code pages in host RAM.
- **Copy-Up on First Write:** Opening a `lowerdir` file with `O_WRONLY`, `O_RDWR`, `O_APPEND`, or `chmod`/`chown` triggers `ovl_copy_up()` inside the kernel: the VFS allocates a new inode in `upperdir`, copies **every byte and xattr** of the file from `lowerdir` to `upperdir`, and redirects the file descriptor.
- **Whiteout Files (`.wh.<name>` & Opaque Directories):** Deleting `/etc/ssl/cert.pem` from `lowerdir` creates a `0/0` character device named `/etc/ssl/.wh.cert.pem` in `upperdir` that suppresses the lower entry during `readdir()`. Replacing a directory creates `.wh..wh..opq` (an opaque xattr `trusted.overlay.opaque = "y"`), masking the entire lower directory tree.

#### 2.2 Inside the OCI Runtime Specification (`config.json`)

`containerd` generates an OCI runtime bundle directory containing `rootfs/` and `config.json` before invoking `runc`. Key fields directly map to kernel syscalls:
- `process.args` & `process.user`: Passed to `execve(2)` and `setresuid(2)`/`setresgid(2)`.
- `process.capabilities`: Sets `bounding`, `effective`, `inheritable`, `permitted`, and `ambient` capability bitmasks.
- `root.readonly: true`: Mounts the merged OverlayFS `/` with `MS_RDONLY` inside `CLONE_NEWNS`.
- `linux.namespaces`: Exact list of namespaces to create or join (`{"type": "network", "path": "/proc/123/ns/net"}` when joining a Kubernetes `pause` sandbox).
- `linux.seccomp`: Compiled BPF syscall allow/deny table loaded via `seccomp(SECCOMP_SET_MODE_FILTER)`.

#### 2.3 Annotated Hardened Runtime Storage Configuration

```yaml
services:
  ledger-worker:
    image: ghcr.io/acme/ledger-worker:1.4.2@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
    # NON-DEFAULT: Mount OverlayFS merged rootfs with MS_RDONLY.
    # Why: Eliminates ovl_copy_up() write amplification, prevents runtime binary tampering,
    # and stops unbounded upperdir disk growth on the host node.
    read_only: true
    # NON-DEFAULT: Mount RAM-backed tmpfs strictly for required scratch paths with noexec,nosuid,nodev.
    # Why: Allows ephemeral socket/temp writes in /tmp while blocking execution of dropped payloads.
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=32m
```

#### 2.4 Low-Level Inspection & Debugging Lab (Week 2)

```bash
# 1. Inspect the exact OverlayFS lowerdir, upperdir, workdir, and merged mount options
docker inspect --format '{{json .GraphDriver.Data}}' <container> | python3 -m json.tool

# 2. Verify live OverlayFS mount entry inside the host kernel mount table
grep overlay /proc/mounts | head -n 5

# 3. Inspect containerd tasks and OCI runtime specs directly via crictl / ctr
ctr -n moby containers ls
ctr -n moby containers info <container-id> | head -n 60

# 4. Trace upperdir mutations (Added/Changed/Deleted whiteouts) in a writable test container
docker diff <container>
```

---

### Week 3: BuildKit DAG, Multi-Stage Builds & Distroless Trade-Offs

#### 2.1 BuildKit Content-Addressable DAG & Cache Internals

Legacy `docker build` executed `Dockerfile` lines sequentially inside a single daemon lock. Docker v29 **BuildKit** parses the `Dockerfile` into an **LLB (Low-Level Builder) Directed Acyclic Graph**:

1. **Parallel Stage Execution & Dead-Code Elimination:** Independent stages (`frontend` and `backend`) compile concurrently; stages never referenced by `--target` or `COPY --from=` are pruned from the DAG completely.
2. **Cache Key Hashing:** Each LLB vertex hashes its instruction text, parent vertex digest, and input file content hashes. Placing `COPY . .` *above* `RUN go mod download` invalidates dependency downloads on every README edit. Copying `go.mod` + `go.sum` first preserves the dependency cache across 99% of commits.
3. **Ephemeral Cache & Secret Mounts:**
   - `--mount=type=cache,target=/go/pkg/mod` attaches a persistent host directory during the `RUN` step **without committing cache files into the final OCI layer tarball**.
   - `--mount=type=secret,id=npmrc,target=/root/.npmrc` mounts a `tmpfs` secret file solely for that `RUN` invocation—never stored in `ENV`, `ARG`, or layer history.

#### 2.2 Distroless vs. Alpine (`musl`) vs. Debian-Slim Engineering Matrix

| Dimension | `debian:bookworm-slim` | `alpine:3.20.3` | `gcr.io/distroless/static-debian12:nonroot` |
| :--- | :--- | :--- | :--- |
| **C Standard Library** | `glibc` | `musl` | None (static ELF) / `glibc` (`cc`/`base`) |
| **Shell & Package Mgr** | `bash` + `apt` | `ash` + `apk` | **None** |
| **CVE Surface** | Medium (~40–90 packages) | Low (~15 packages) | **Minimal** (`ca-certificates`, `tzdata`, `/etc/passwd`) |
| **Hidden Runtime Pitfalls** | Higher scanner noise | `musl` smaller default thread stack (`128 KB` vs `8 MB`), slower `malloc` under high concurrency, DNS `resolv.conf` differences | Requires static binary (`CGO_ENABLED=0`) or `distroless/cc`; no `docker exec sh` |

#### 2.3 Production-Grade Annotated Multi-Stage Dockerfile

```dockerfile
# syntax=docker/dockerfile:1.10
# NON-DEFAULT: Pin BuildKit frontend parser explicitly so mount flags and heredocs behave identically
# across developer workstations and CI runners regardless of local daemon age.

# Stage 1: Ephemeral builder pinned by exact version (never :latest)
FROM golang:1.23.4-bookworm AS builder

WORKDIR /src

# NON-DEFAULT: Copy lockfiles before source code.
# Why: Prevents source edits from invalidating the expensive module download vertex in BuildKit's LLB DAG.
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download -x

COPY cmd/ ./cmd/
COPY internal/ ./internal/

# NON-DEFAULT: CGO_ENABLED=0 forces static linking (zero dependency on host glibc/ld-linux.so).
# -trimpath strips local workspace paths from stack traces; -s -w removes DWARF/symbol tables (~30% smaller).
RUN --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -trimpath -ldflags="-s -w" -o /out/orders-api ./cmd/orders-api

# Stage 2: Minimal distroless nonroot runtime (zero shell, zero package manager)
FROM gcr.io/distroless/static-debian12:nonroot

# NON-DEFAULT: Assign ownership at COPY time (--chown=65532:65532) so runtime runs read-only without chmod layers.
COPY --from=builder --chown=65532:65532 /out/orders-api /orders-api

# NON-DEFAULT: Listen on unprivileged port >= 1024 so the process never needs CAP_NET_BIND_SERVICE.
EXPOSE 8080

# NON-DEFAULT: Numeric UID/GID 65532 ensures Kubernetes runAsNonRoot validation succeeds without /etc/passwd lookups.
USER 65532:65532

# NON-DEFAULT: Exec-form JSON array runs /orders-api directly as PID 1 so SIGTERM reaches the server handler.
ENTRYPOINT ["/orders-api"]
```

#### 2.4 Low-Level Inspection & Debugging Lab (Week 3)

```bash
# 1. Verify the compiled binary has zero dynamic shared library dependencies
docker run --rm --entrypoint "" bootcamp/orders-api:1.0.0 ldd /orders-api 2>&1 || true
# Better: inspect ELF headers from builder stage or host `file` / `readelf -d`
readelf -d ./orders-api | grep NEEDED || echo "Static ELF confirmed"

# 2. Inspect OCI Config JSON (User, Entrypoint, Env) and layer history for secret leaks
docker inspect --format '{{json .Config}}' bootcamp/orders-api:1.0.0 | python3 -m json.tool
docker history --no-trunc bootcamp/orders-api:1.0.0
```

---

### Week 4: Rootless Security, Capabilities, `seccomp-bpf`, Hadolint & Trivy

#### 2.1 Capability Sets & `no-new-privileges`

In Linux `task_struct->cred`, capabilities are split across bitmasks: `CapPermitted` (ceiling), `CapEffective` (checked by kernel syscalls), `CapBnd` (bounding set limiting `execve`), and `CapAmb` (ambient capabilities inherited across `execve` by non-root binaries). By default, Docker leaves **14 capabilities** enabled—including `CAP_NET_RAW` (allowing raw ICMP/packet spoofing inside container networks) and `CAP_CHOWN`.

Hardened containers must enforce:
1. `cap_drop: ["ALL"]` — zeroes `CapEffective`, `CapPermitted`, and `CapBnd`.
2. `security_opt: ["no-new-privileges:true"]` — sets `PR_SET_NO_NEW_PRIVS` in `task_struct`, permanently blocking `setuid`/`setgid` binaries (like `sudo` or `ping`) and file capabilities from elevating privileges after `execve`.
3. **Default `seccomp-bpf` Profile & Architecture:** Every syscall issued by a container (`read`, `write`, `socket`, `execve`) triggers a trap into the kernel, where an attached **extended BPF filter** inspects `seccomp_data.nr` (architecture-verified syscall number) and arguments. Docker's default profile operates as an **allowlist** of ~300+ safe syscalls while blocking ~44 high-risk syscalls (`keyctl`, `add_key`, `kexec_load`, `mount`, `umount2`, `ptrace` on older kernels, `userfaultfd`, `unshare`/`clone` with `CLONE_NEWUSER` on hardened profiles). If an attacker achieves RCE inside your container and attempts a kernel exploit via `io_uring_setup` or `userfaultfd`, the kernel returns `EPERM` before the vulnerable syscall handler even runs.
4. **Rootless Docker (`CLONE_NEWUSER` + `newuidmap`):** Runs `dockerd`, `containerd`, and `slirp4netns`/`pasta` completely without host root privileges. Using `/etc/subuid` and `/etc/subgid` (typically allocating `65,536` subordinate UIDs such as `100000:65536`), `newuidmap` writes `/proc/<pid>/uid_map` so container `UID 0` maps to host `UID 100000`, and container `UID 65532` maps to host `UID 165531`. Even if a container breakout occurs, the escaped process holds zero host `UID 0` capabilities and cannot read `/etc/shadow` or bind host network devices.

#### 2.2 Production-Grade Annotated Docker Compose Specification

```yaml
services:
  orders-api:
    image: bootcamp/orders-api:1.0.0
    # NON-DEFAULT: Explicit numeric non-root UID/GID matching distroless nonroot user.
    user: "65532:65532"
    # NON-DEFAULT: Lock OverlayFS upperdir read-only and drop all 41 Linux capabilities.
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=16m
    ports:
      # NON-DEFAULT: Bind loopback (127.0.0.1) only so local services are never exposed on LAN interfaces.
      - "127.0.0.1:8080:8080"
    networks:
      - edge_net
      - backend_net
    depends_on:
      redis:
        condition: service_healthy
    deploy:
      resources:
        limits:
          cpus: "0.50"
          memory: 64M

  redis:
    image: redis:7.4.1-alpine
    user: "999:999"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=16m
    # NON-DEFAULT: Disable RDB/AOF disk snapshots on read-only rootfs for stateless cache mode.
    command: ["redis-server", "--save", "", "--appendonly", "no"]
    networks:
      # NON-DEFAULT: Attached solely to internal backend_net (zero host/internet route).
      - backend_net
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 3
    deploy:
      resources:
        limits:
          cpus: "0.50"
          memory: 128M

networks:
  edge_net:
    driver: bridge
  backend_net:
    driver: bridge
    # NON-DEFAULT: Internal bridge disables default gateway and MASQUERADE NAT completely.
    internal: true
```

#### 2.3 Low-Level Inspection & Debugging Lab (Week 4)

```bash
# 1. Inspect capability bitmasks & NoNewPrivs flag directly in /proc/<pid>/status
PID=$(docker inspect --format '{{.State.Pid}}' <container>)
grep -E '^(Uid|Gid|Cap|NoNewPrivs|Seccomp)' "/proc/${PID}/status"
# Decode CapEff hex bitmask on the host
capsh --decode=0000000000000000

# 2. Lint Dockerfile and scan both OCI image and Compose config
hadolint Dockerfile
trivy config --severity HIGH,CRITICAL --exit-code 1 .
trivy image --severity HIGH,CRITICAL --exit-code 1 bootcamp/orders-api:1.0.0
```

---

## Section 3: Production Failure Modes & Edge Cases

### Failure Mode 1: CFS CPU Throttling Tail-Latency Deadlock on Multi-Threaded Runtimes

- **Root-Cause Mechanics:** A Go, Node.js, or JVM service is assigned a `0.5` vCPU cgroup limit (`cpu.max = 50000 100000`). On a 32-core host, the Go runtime reads `/proc/cpuinfo` (`32` cores) unless `GOMAXPROCS` is tuned (e.g., `automaxprocs`), spawning 32 OS threads. During a burst of 32 concurrent requests, all 32 threads run in parallel and exhaust the `50 ms` cgroup quota in **`1.56 ms` of wall time**. The CFS bandwidth controller freezes the entire process for the remaining **`98.44 ms`**, causing downstream gRPC/HTTP health probes to time out even while overall host CPU utilization is < 10%.
- **Detection:** Inspect `nr_throttled` and `throttled_usec` in `/sys/fs/cgroup/.../cpu.stat` and `cpu.pressure`.
- **Prevention:** Tune runtime thread pools (`GOMAXPROCS`) to match cgroup quota and avoid overly aggressive CPU `limits` on latency-sensitive services.

### Failure Mode 2: PID 1 Signal Swallowing & Zombie Process Exhaustion

- **Root-Cause Mechanics:** Using shell-form `CMD python3 server.py` spawns `/bin/sh -c "python3 server.py"` as `PID 1`. Because the Linux kernel strips default `SIGTERM` handlers for `PID 1` (`SIG_DFL` is ignored for `PID 1`!), `docker stop` / Kubernetes `SIGTERM` does nothing. The orchestrator waits the entire `30s` grace period before firing `SIGKILL`, dropping active HTTP requests and slowing deployments. Simultaneously, if `server.py` forks child helpers that die after their parent, `PID 1` shell may fail to reap them, leaving `Z` (zombie) entries consuming `pids.max` slots until `fork: Resource temporarily unavailable` crashes the container.
- **Detection:** `ps -eo pid,ppid,stat,comm` inside namespace shows `/bin/sh` at PID 1 or `Z` state processes; `grep SigIgn /proc/<pid>/status` reveals bit 15 (`SIGTERM`) set.
- **Prevention:** Always use **exec-form** `ENTRYPOINT ["/binary"]` and implement explicit `SIGTERM` signal handling in application code (or `--init` / `tini` when spawning subprocesses).

### Failure Mode 3: OverlayFS Copy-Up I/O Storm & `ARG`/`ENV` Secret Leakage

- **Root-Cause Mechanics:** Placing a mutable SQLite/BoltDB file or rotating log file inside an image `lowerdir` forces `ovl_copy_up()` on the first write—synchronously duplicating the entire file into `upperdir`, exhausting overlay disk space and stalling `write(2)` syscalls. Separately, passing build tokens via `ARG NPM_TOKEN` or `ENV API_KEY` embeds plaintext credentials into the immutable OCI Config JSON (`docker history` / `docker inspect`), leaking secrets to anyone able to pull the image.
- **Detection:** `docker diff <container>` shows large `C` (changed) files; `docker history --no-trunc` exposes plaintext `ENV`/`ARG` values.
- **Prevention:** Enforce `read_only: true` + `tmpfs`/volumes for mutable state, and use BuildKit `--mount=type=secret` for build-time credentials.

### Failure Mode 4: Rootless `subuid` Exhaustion & `CAP_NET_BIND_SERVICE` Misconfiguration

- **Root-Cause Mechanics:** When migrating hardened workloads to rootless `containerd` or Kubernetes user namespaces, an image configured with `EXPOSE 80` or `USER 65532` fails to bind TCP port `80` with `EACCES (Permission denied)` because ports `< 1024` are privileged inside a network namespace unless `net.ipv4.ip_unprivileged_port_start=0` is set or `CAP_NET_BIND_SERVICE` is retained. Simultaneously, if `/etc/subuid` allocates fewer than `65,536` IDs for the rootless daemon user, images with high UIDs (`65532`) fail during `tar` layer extraction with `lchown: invalid argument`.
- **Detection:** `grep -E 'subuid|subgid'` / `cat /proc/self/uid_map` shows truncated ID ranges; `strace -e bind` shows `EACCES` on port `< 1024`.
- **Prevention:** Always bind unprivileged application ports (`8080`, `8443`), allocate at least `65,536` subordinate UIDs/GIDs in `/etc/subuid` and `/etc/subgid`, and drop `CAP_NET_BIND_SERVICE` alongside `ALL` other capabilities.

---

## Section 4: Hands-On Deep-Dive Labs

> **Zero-Spoilers Rule:** Complete [ADR-001: Container Runtime, Base Image Selection & Security Baseline](../docs/adr/001-container-runtime-and-base-image.md) **before** writing any `Dockerfile` or `compose.yaml`. Build your own implementations independently using the engineering constraints and verification commands below.

### Lab 1: Kernel Namespaces, Cgroups v2 & PSI Contention Lab

- **Prerequisites:** Linux host or WSL2 running cgroups v2 (`cgroup2fs`), `strace`, `util-linux` (`unshare`, `lsns`, `nsenter`).
- **Objectives:** Construct an isolated process environment using raw syscalls (`unshare`) and enforce cgroup v2 CPU/memory ceilings while observing PSI pressure.
- **Tasks:**
  1. Run `strace -f -e trace=clone,unshare,execve` on `unshare --pid --fork --mount-proc --uts bash` to observe the exact kernel syscalls creating the namespace boundary.
  2. Inside the namespace, verify `PID 1` isolation and hostname isolation without root host leakage.
  3. Create a cgroup v2 leaf `/sys/fs/cgroup/lab-psi`, configure `cpu.max` to `20000 100000` and `memory.max` to `33554432`, attach a test process, and capture `cpu.stat` (`nr_throttled`), `memory.pressure` (`some`/`full`), and `memory.events` (`oom_kill`) under synthetic CPU and memory stress.
- **Verification Criteria:** Sanitized `strace`, `cpu.stat`, `memory.pressure`, and `memory.events` outputs documented; `/sys/fs/cgroup/lab-psi` cleaned up.

### Lab 2: OverlayFS Copy-Up, Whiteouts & OCI Bundle Inspection

- **Prerequisites:** Docker Engine `v29+`, `ctr` (or `runc` / `docker inspect`).
- **Objectives:** Prove how OverlayFS `lowerdir`/`upperdir`/whiteouts behave and inspect `containerd-shim-runc-v2` survival.
- **Tasks:**
  1. Launch a pinned `alpine:3.20.3` container (`--cap-drop ALL --user 1000:1000`) and locate its `LowerDir`, `UpperDir`, `WorkDir`, and `MergedDir` via `docker inspect`.
  2. Delete a file inherited from the base image inside a writable test container and observe the `.wh.<filename>` whiteout created in `UpperDir` (`docker diff`).
  3. Re-launch with `--read-only --tmpfs /tmp:rw,noexec,nosuid,size=16m` and verify writes outside `/tmp` fail with `EROFS` (`Read-only file system`) and `tmpfs` blocks executing a shell script (`Permission denied` from `noexec`).
  4. Verify `ps -ef --forest` shows `containerd-shim-runc-v2` as parent while `runc` is absent after startup.
- **Verification Criteria:** Documented `GraphDriver.Data`, whiteout evidence, and `noexec` verification in ADR-001.

### Lab 3: BuildKit Multi-Stage Distroless Microservice

- **Prerequisites:** A minimal Go or Rust HTTP service listening on port `8080` exposing `/healthz`, `hadolint`, `trivy`, `readelf`.
- **Objectives:** Engineer a deterministic, shell-less, non-root OCI image under `25 MB` with zero `HIGH`/`CRITICAL` CVEs.
- **Tasks:**
  1. Complete ADR-001 Sections 1–4 justifying builder image, distroless runtime, static linking (`CGO_ENABLED=0`), and `.dockerignore` boundaries.
  2. Author `.dockerignore` and a 2-stage BuildKit `Dockerfile` using lockfile-first `COPY`, `--mount=type=cache`, `USER 65532:65532`, and exec-form `ENTRYPOINT` (zero `:latest`, zero `ARG`/`ENV` secrets).
  3. Measure cache hit speed when modifying 1 line of application code vs. modifying `go.mod`.
  4. Verify static linkage (`readelf -d`), zero shell (`docker exec ... sh` fails), `hadolint` exit `0`, and `trivy image --severity HIGH,CRITICAL --exit-code 1` exit `0`.
- **Verification Criteria:** Image size `< 25 MB`, `Config.User == "65532:65532"`, `hadolint` and `trivy image` exit `0`.

### Lab 4 (Week 4 Capstone): Hardened Multi-Tier Compose Stack & Capability Audit

- **Prerequisites:** Lab 3 image, Docker Compose v2, `trivy`, `nsenter`.
- **Objectives:** Deploy a micro-segmented multi-container stack, inspect kernel capability masks in `/proc`, and audit an insecure container specification.
- **Tasks:**
  1. Author `compose.yaml` pairing your Lab 3 API with `redis:7.4.1-alpine` enforcing `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges:true`, `tmpfs` (`noexec,nosuid`), cgroup CPU/memory limits, `healthcheck`, and an `internal: true` backend network.
  2. From the host, inspect `/proc/<pid>/status` (`Uid`, `CapEff`, `NoNewPrivs`, `Seccomp`) for both running containers and verify `CapEff` decodes to `0000000000000000` (`empty`) and `Seccomp: 2` (BPF filter mode).
  3. Use `nsenter --target <pid> --net` to prove `redis` has zero default route to the internet while `orders-api` reaches `redis:6379` over `internal: true`.
  4. Audit an insecure specimen (`FROM ubuntu:latest`, `ENV API_SECRET=...`, `privileged: true`, `network_mode: host`, `/var/run/docker.sock` mount) with `hadolint` and `trivy config`, cataloging every kernel/network escape risk in ADR-001.
- **Verification Criteria:** `docker compose config --quiet` and `trivy config --severity HIGH,CRITICAL --exit-code 1 compose.yaml` pass with zero findings; `/proc/<pid>/status` proves zero capabilities and active seccomp BPF.

---

## Section 5: The "Write the Docs" Gate & Engineering Review Rubric

Before opening any Month 1 Pull Request, complete [ADR-001: Container Runtime, Base Image Selection & Security Baseline](../docs/adr/001-container-runtime-and-base-image.md). Submissions are graded against this strict rubric:

| Review Dimension | Passing Criteria (100% Required) | Automatic Rejection Trigger |
| :--- | :--- | :--- |
| **Kernel & Runtime Reasoning** | Explains `clone`/`unshare`/cgroups v2/OverlayFS/shim lifecycle and justifies static distroless vs. `musl` Alpine vs. `glibc` Debian. | Generic "smaller image is better" prose without libc/debugging/syscall trade-offs. |
| **BuildKit & Caching Design** | Mermaid diagram and `.dockerignore` explain LLB DAG vertex caching and secret-mount hygiene. | `COPY . .` before dependency download, or secrets passed in `ARG`/`ENV`. |
| **Zero-Trust Runtime Posture** | Numeric non-root `USER`, `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges:true`, `seccomp`, `internal: true` network. | Any `:latest` tag, `UID 0`, `privileged: true`, or host-socket bind. |
| **Empirical Verification** | Records passing `hadolint`, `trivy image`, `trivy config`, and `/proc/<pid>/status` capability/seccomp proof. | Unverified claims or missing scanner outputs. |
