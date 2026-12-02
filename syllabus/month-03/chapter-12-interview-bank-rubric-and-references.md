# Month 3 — Chapter 12: System Design Interview Bank, Rubric & References

- **Parent Volume:** [Month 3 Handbook Index](../month-03.md)
- **Mandatory Deliverable:** [Architecture 003: K8s Control Plane & Networking](../../docs/architecture/003-k8s-control-plane-and-networking.md)

---

## 1. System Design Interview Questions

1. **Informer & `etcd` Protection:** *How does Kubernetes prevent 50 controllers and 1,000 nodes from DDoSing `etcd` with constant polling?* (Informer `List-Watch` + local `Indexer` cache + `allowWatchBookmarks` + Protobuf + API Priority & Fairness `FlowSchema` shuffle sharding.)
2. **`etcd` Quorum & Disk Latency:** *Why is a 2-node `etcd` cluster worse than a 1-node cluster, and why does slow EBS `gp2` disk I/O freeze `kubectl` cluster-wide?* (`floor(2/2)+1 = 2`, 0 fault tolerance with 2 failure points; WAL `fsync > 25 ms` triggers Raft leader election storms.)
3. **The `pause` Container:** *Why does a Pod keep the exact same IP address across 10 `CrashLoopBackOff` container restarts?* (`pause` holds `CLONE_NEWNET` and `eth0` open; restarting app containers re-attach via `setns(2)`.)
4. **`kube-proxy` `iptables` vs. `IPVS` vs. Cilium eBPF:** *What breaks in `iptables` mode at 10,000 Services, and how do `IPVS` and Cilium eBPF solve it?* (`O(N)` linear chains + full-table `iptables-restore` lock vs. `O(1)` IPVS hash / eBPF `cgroup/connect4` socket rewrite bypassing `conntrack`.)
5. **CoreDNS `ndots:5` Amplification:** *Why does calling `api.stripe.com` from a Pod generate 8 DNS packets instead of 2, and how do you fix it?* (`ndots:5` walks 3 search suffixes x `A`+`AAAA`; fix via trailing dot `.`, `ndots: 2`, and NodeLocal DNSCache.)
6. **Zero-Downtime Rollout `502` Race:** *Why can `kubectl rollout restart` return transient `502` errors even with `readinessProbe` and `maxUnavailable: 0`?* (`EndpointSlice` removal -> `kube-proxy` sync across nodes lags `1–3s` behind `kubelet` `SIGTERM`; fix with `>= 5s` graceful drain before closing listener.)

---

## 2. Architecture 003 Engineering Review Rubric

| Review Dimension | Passing Criteria (100% Required) | Automatic Rejection Trigger |
| :--- | :--- | :--- |
| **Control Plane & `etcd`** | Models `kube-apiserver` admission + `etcd` Raft quorum + Informer loops. | Recommending 2-node `etcd` or ignoring WAL `fsync` latency. |
| **Packet & DNS Proof** | Records `iptables`/`conntrack` + `tcpdump`/`dig` `ndots:5` reduction evidence. | Unverified Service/DNS claims without `EndpointSlice` or `dig` output. |
| **Zero-Trust & Rollouts** | Pinned tags, `runAsNonRoot`, `readOnlyRootFilesystem`, `drop: [ALL]`, `requests`/`limits`, probes, `immutable: true` ConfigMaps, `maxUnavailable: 0`. | Missing limits/probes, `:latest` tags, or `502` termination race unmitigated. |

---

## 3. Official References & Further Reading

- Kubernetes Architecture, Controllers & API Priority/Fairness: <https://kubernetes.io/docs/concepts/architecture/>
- Operating `etcd` Clusters & Raft Consensus: <https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/>
- Virtual IPs, Service Proxies & DNS (`ndots` / NodeLocal DNSCache): <https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/>
- Kubernetes `Lease` Coordination & `EndpointSlices`: <https://kubernetes.io/docs/concepts/architecture/leases/>
