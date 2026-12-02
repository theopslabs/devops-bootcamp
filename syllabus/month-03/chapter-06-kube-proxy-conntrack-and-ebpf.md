# Month 3 — Chapter 6: `kube-proxy` (`iptables`/`IPVS`/eBPF) & `nf_conntrack`

- **Parent Volume:** [Month 3 Handbook Index](../month-03.md)
- **Mandatory Deliverable:** [Architecture 003: K8s Control Plane & Networking](../../docs/architecture/003-k8s-control-plane-and-networking.md)

---

## 1. Learning Objectives

1. **Trace `ClusterIP` Virtual IP Translation:** Contrast `iptables` `O(N)` `KUBE-SVC-*` chains against `IPVS` `O(1)` kernel hash tables and Cilium eBPF `cgroup/connect4` socket translation.
2. **Size `nf_conntrack` & Trace `externalTrafficPolicy: Local`:** Explain `KUBE-MARK-MASQ` SNAT hairpinning and how `Local` preserves client source IP.

---

## 2. Core Concepts & Data Plane Comparisons

A Kubernetes `ClusterIP` (`10.96.x.x`, allocated by `kube-apiserver`'s `IPAllocator` bitmap from `--service-cluster-ip-range`) is a **virtual IP** that exists only in kernel forwarding tables maintained by `kube-proxy` on every node (whereas Pod IPs come from per-node `--cluster-cidr` subnets):

| Data Plane Mode | Kernel Mechanism | Lookup Complexity | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`iptables`** | Sequential `KUBE-SVC-*` chains + `nf_conntrack` | `O(N)` (`> 5,000` Services degrades) | Full-table `iptables-restore` lock churn & CPU spikes |
| **`IPVS`** | Netfilter `ip_vs` hash table | `O(1)` (`> 20,000` Services cleanly) | Supports `rr`, `lc`, `sh`; incremental netlink updates |
| **Cilium eBPF** | `cgroup/connect4` socket rewrite | `O(1)` (bypasses `conntrack` NAT) | Lowest latency; eliminates `kube-proxy` daemon |

- **Kernel `nf_conntrack` Sizing Formula:** On nodes running `iptables` or `IPVS`, each tracked connection consumes ~320 bytes of unswappable kernel slab memory. Linux calculates default `nf_conntrack_max` from RAM (`RAM_bytes / 16384 / (64bit ? 2 : 1)`), with `hashsize = nf_conntrack_max / 4`. If `hashsize` is too small relative to `nf_conntrack_max`, linked-list bucket collisions spike softIRQ CPU (`si%` in `top`) during high connection churn.
- **`KUBE-MARK-MASQ`, SNAT & `externalTrafficPolicy: Local`:** When an external `NodePort` or `LoadBalancer` packet arrives at Node A while the selected Pod runs on Node B, `kube-proxy` must rewrite **both** destination IP (DNAT -> Pod B) **and** source IP (`KUBE-MARK-MASQ` -> SNAT to Node A's IP) so return traffic routes back through Node A. Setting `externalTrafficPolicy: Local` restricts forwarding strictly to Pods on the receiving node—preserving real client source IP and eliminating cross-node hops, at the cost of uneven traffic distribution if Pods are unevenly spread.

```bash
cat /proc/sys/net/netfilter/nf_conntrack_count /proc/sys/net/netfilter/nf_conntrack_max
iptables-save -t nat | grep -E 'orders-api-svc|KUBE-SVC-'
```

- **Reference:** Virtual IPs & Service Proxies: <https://kubernetes.io/docs/reference/networking/virtual-ips/>
