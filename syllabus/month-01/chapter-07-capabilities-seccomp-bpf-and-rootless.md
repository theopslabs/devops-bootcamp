# Month 1 — Chapter 7: Capabilities, `seccomp-bpf` & Rootless Execution

- **Parent Volume:** [Month 1 Handbook Index](../month-01.md)
- **Mandatory Deliverable:** [ADR-001: Container Runtime & Base Image Selection](../../docs/adr/001-container-runtime-and-base-image.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Audit Linux Capability Bitmasks:** Decode `CapEff`, `CapPrm`, `CapBnd`, and `CapAmb` in `/proc/<pid>/status` and prove zero capabilities (`0000000000000000`) via `cap_drop: [ALL]`.
2. **Explain `seccomp-bpf` & `no-new-privileges`:** Trace how BPF syscall allowlists block kernel exploits (`kexec_load`, `userfaultfd`, `mount`) and how `PR_SET_NO_NEW_PRIVS` defeats `setuid` binaries.
3. **Architect Rootless Containers (`CLONE_NEWUSER`):** Explain `/etc/subuid` + `newuidmap` UID mapping so container `UID 0` holds zero host root privileges.

---

## 2. Core Concepts & Kernel Security Mechanics

```mermaid
flowchart LR
  SYSCALL["Container Process Calls Syscall (e.g., socket / mount)"] --> NNP["no-new-privileges Check (PR_SET_NO_NEW_PRIVS=1)"]
  NNP --> SECCOMP["seccomp-bpf Filter (Allowlist ~300 safe syscalls; EPERM on ~44 risky syscalls)"]
  SECCOMP --> CAPS["Capability Check (CapEff == 0x0000000000000000)"]
  CAPS --> USERNS["User Namespace Map (Container 65532 -> Host 165531)"]
```

- **Default Docker Capabilities Danger:** Docker grants ~14 capabilities by default, including `CAP_NET_RAW` (raw packet crafting/ARP spoofing) and `CAP_CHOWN`. Dropping `ALL` (`cap_drop: ["ALL"]`) and binding unprivileged ports (`>= 1024`, eliminating `CAP_NET_BIND_SERVICE`) leaves zero kernel capability bits set.
- **`seccomp-bpf`:** Inspects `seccomp_data.nr` on every kernel entry, returning `EPERM` before vulnerable kernel handlers execute.
- **Rootless `subuid` Mapping:** `newuidmap` writes `/proc/<pid>/uid_map` mapping `65,536` subordinate UIDs (`100000:65536`), neutralizing host-root impact on container escape.

---

## 3. Technology Comparisons & Design Trade-Offs

| Control | Overhead | Protection Scope |
| :--- | :--- | :--- |
| **`USER 65532:65532`** | Zero | Prevents root UID inside container namespace |
| **`cap_drop: [ALL]`** | Zero | Strips all 41 Linux kernel capabilities |
| **`no-new-privileges:true`** | Zero | Blocks `setuid`/`setgid` binary elevation |
| **`seccomp-bpf` (`RuntimeDefault`)** | Negligible (`ns` per syscall) | Blocks ~44 high-risk kernel syscalls |
| **Rootless (`CLONE_NEWUSER`)** | Minimal (`slirp4netns`/`pasta` net) | Maps container UIDs to unprivileged host UIDs |

---

## 4. Best Practices & Anti-Patterns

- **Best Practice:** Always enforce `USER 65532:65532`, `cap_drop: ["ALL"]`, `no-new-privileges:true`, and unprivileged ports (`8080`).
- **Anti-Pattern:** Setting `privileged: true` (disables cgroups device restrictions, seccomp, AppArmor, and grants *all* 41 capabilities!).

---

## 5. Hands-On Inspection Commands

```bash
# Inspect capability masks, NoNewPrivs, and Seccomp mode (2 = BPF filter) in /proc
PID=$(docker inspect --format '{{.State.Pid}}' <container>)
grep -E '^(Uid|Gid|Cap|NoNewPrivs|Seccomp)' "/proc/${PID}/status"
capsh --decode=0000000000000000
```

---

## 6. Real-World Engineering Scenario & Practical Exercise

- **Scenario:** A container running as `UID 0` with default `CAP_NET_RAW` is compromised via an SSRF/RCE flaw and performs ARP/ICMP spoofing against sibling containers on the bridge network. **Fix:** `cap_drop: [ALL]` + `USER 65532:65532` + `no-new-privileges:true`.
- **Exercise:** Inspect `/proc/<pid>/status` on a default `alpine` container vs. a hardened container (`--cap-drop ALL --security-opt no-new-privileges:true --user 1000:1000`) and compare `CapEff`, `NoNewPrivs`, and `Seccomp` lines.

---

## 7. Interview Questions & Official References

1. *What does `NoNewPrivs: 1` prevent inside a Linux container?* (Blocks `execve` from granting elevated privileges via `setuid`/`setgid` bits or file capabilities.)
2. *Why do production images bind port `8080` instead of `80`?* (Binding `< 1024` requires `CAP_NET_BIND_SERVICE` unless `ip_unprivileged_port_start` is lowered, violating `cap_drop: [ALL]`.)

- Linux `seccomp(2)` & `capabilities(7)` Manual Pages: <https://man7.org/linux/man-pages/man7/capabilities.7.html>
