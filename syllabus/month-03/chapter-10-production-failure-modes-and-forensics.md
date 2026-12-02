# Month 3 — Chapter 10: Production Failure Modes & Packet Forensics

- **Parent Volume:** [Month 3 Handbook Index](../month-03.md)
- **Mandatory Deliverable:** [Architecture 003: K8s Control Plane & Networking](../../docs/architecture/003-k8s-control-plane-and-networking.md)

---

## 1. Four Catastrophic Kubernetes Core Failure Modes

### Failure Mode 1: `nf_conntrack` Table Exhaustion Dropping Cluster-Wide Packets
- **Mechanics:** Every `ClusterIP` TCP/UDP flow through `iptables` `kube-proxy` allocates an entry in the node's fixed-size kernel `nf_conntrack` hash table (often capped at `131,072` entries on 4-vCPU nodes). High-QPS microservices calling external APIs without `ndots` tuning generate 8 short-lived UDP DNS flows per HTTP call, each held in `nf_conntrack` for `30s`. Once `nf_conntrack_count == nf_conntrack_max`, the Linux kernel silently drops new `SYN` and DNS packets (`dmesg`: `nf_conntrack: table full, dropping packet`) while Pods still appear `Running` and `Ready`.
- **Detection & Prevention:** `dmesg -T | grep nf_conntrack`, `cat /proc/sys/net/netfilter/nf_conntrack_count`; mitigate with NodeLocal DNSCache (`NOTRACK`), Cilium eBPF `kube-proxy` replacement, and RAM-proportional `nf_conntrack_max`.

### Failure Mode 2: CoreDNS `ndots:5` Search-Path Amplification Outage
- **Mechanics:** External HTTPS calls generate 4x–5x `NXDOMAIN` DNS traffic across `search` suffixes, saturating CoreDNS CFS CPU (`nr_throttled` spikes) and cascading into cluster-wide `504` timeouts.
- **Detection & Prevention:** `tcpdump port 53` shows repeated `.svc.cluster.local` `NXDOMAIN` replies; mitigate with trailing dot `.`, `dnsConfig` `ndots: "2"`, and NodeLocal DNSCache.

### Failure Mode 3: `etcd` `fsync` Leader-Election Storm & `NOSPACE` Freeze
- **Mechanics:** Slow `gp2` EBS disks (`wal_fsync > 25 ms`) trigger continuous Raft elections (`500 etcdserver: leader changed`), while uncompacted `bbolt` hits its `2 GiB` quota (`ALARM: NOSPACE`) and locks the cluster read-only.
- **Detection & Prevention:** `etcdctl alarm list`, `etcd_disk_wal_fsync_duration_seconds`; mitigate with NVMe/`>= 3,000 IOPS` disks, auto-compaction, and periodic `etcdctl defrag`.

### Failure Mode 4: Concurrent `EndpointSlice` Removal vs. `SIGTERM` `502`s
- **Mechanics:** `kubelet` closes Pod sockets before `kube-proxy` removes the Pod IP from remote nodes' `iptables` (`1–3s` propagation lag), causing transient `502 Bad Gateway` bursts during rollouts.
- **Detection & Prevention:** Correlate Ingress `502`s with `ReplicaSet` scale-down timestamps; enforce `maxUnavailable: 0` + `>= 5s` graceful drain delay on `SIGTERM`.
