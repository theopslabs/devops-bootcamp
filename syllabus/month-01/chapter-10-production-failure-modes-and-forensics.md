# Month 1 — Chapter 10: Production Failure Modes & Forensics

- **Parent Volume:** [Month 1 Handbook Index](../month-01.md)
- **Mandatory Deliverable:** [ADR-001: Container Runtime & Base Image Selection](../../docs/adr/001-container-runtime-and-base-image.md)

---

## 1. Learning Objectives

Diagnose and prevent the four most destructive container runtime failure modes in production using kernel-level forensic commands.

---

## 2. Four Catastrophic Production Failure Modes

### Failure Mode 1: CFS CPU Throttling Tail-Latency Deadlock
- **Mechanics:** A `0.5` vCPU cgroup limit (`cpu.max = 50000 100000`) on a 32-core host lets 32 un-tuned runtime threads burn `50 ms` of quota in `1.56 ms`, freezing the process for `98.44 ms` every `100 ms` period.
- **Forensics:** `cat /sys/fs/cgroup/.../cpu.stat` (`nr_throttled`, `throttled_usec`), `cpu.pressure`.
- **Prevention:** Match `GOMAXPROCS` / thread pools to cgroup quota (`automaxprocs`).

### Failure Mode 2: PID 1 `SIGTERM` Swallowing & Zombie Exhaustion
- **Mechanics:** Shell-form `CMD python3 app.py` runs `/bin/sh -c` as `PID 1`, ignoring `SIGTERM` (`SigIgn`) until `SIGKILL` (`Exit 137`) after 30s and leaking `Z` zombie children until `pids.max` blocks `fork()`.
- **Forensics:** `ps -eo pid,ppid,stat,comm`, `grep SigIgn /proc/<pid>/status`.
- **Prevention:** Exec-form `ENTRYPOINT ["/binary"]` with explicit `SIGTERM` handler (or `--init`).

### Failure Mode 3: OverlayFS Copy-Up I/O Storm & `ARG`/`ENV` Secret Leakage
- **Mechanics:** Writing to a large file in `lowerdir` triggers synchronous `ovl_copy_up()` duplication into `upperdir`; passing secrets via `ARG`/`ENV` embeds plaintext credentials into OCI Config JSON.
- **Forensics:** `docker diff <container>`, `docker history --no-trunc <image>`.
- **Prevention:** `read_only: true` + `tmpfs`/volumes; BuildKit `--mount=type=secret`.

### Failure Mode 4: Rootless `subuid` Exhaustion & Port `< 1024` `EACCES`
- **Mechanics:** Images listening on port `80` fail under `cap_drop: [ALL]` + `USER 65532` with `EACCES`, while `< 65536` `/etc/subuid` allocations fail `tar` extraction (`lchown: invalid argument`).
- **Forensics:** `strace -e bind`, `cat /proc/self/uid_map`.
- **Prevention:** Bind port `>= 1024` (`8080`) and allocate `>= 65536` subordinate IDs in `/etc/subuid`.
