# Month 3 — Chapter 7: CoreDNS Resolution & `ndots:5` Amplification

- **Parent Volume:** [Month 3 Handbook Index](../month-03.md)
- **Mandatory Deliverable:** [Architecture 003: K8s Control Plane & Networking](../../docs/architecture/003-k8s-control-plane-and-networking.md)

---

## 1. Learning Objectives

1. **Calculate `ndots:5` Search-Path Amplification:** Trace why calling `api.stripe.com` (2 dots < 5) inside a Pod fires 8 UDP DNS packets (`A` + `AAAA` across 4 search suffixes) instead of 2.
2. **Eliminate CoreDNS & `conntrack` Saturation:** Apply trailing dots (`api.stripe.com.`), `dnsConfig.options` (`ndots: 2`), and NodeLocal DNSCache (`NOTRACK`).

---

## 2. Core Concepts & Amplification Math

Every Pod receives `/etc/resolv.conf` pointing to CoreDNS (`10.96.0.10`) with:
```text
search production.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```
`ndots:5` tells `glibc`/`musl` that any hostname with fewer than 5 dots is *relative*, appending every `search` suffix before trying the absolute FQDN:
1. `api.stripe.com.production.svc.cluster.local` (`NXDOMAIN` A + AAAA)
2. `api.stripe.com.svc.cluster.local` (`NXDOMAIN` A + AAAA)
3. `api.stripe.com.cluster.local` (`NXDOMAIN` A + AAAA)
4. `api.stripe.com.` (`NOERROR` A + AAAA)

Because standard `glibc` issues **both** IPv4 (`A`) and IPv6 (`AAAA`) queries in parallel (**8 UDP packets instead of 2!**), `ndots:5` multiplies external DNS QPS by **4x–5x**, saturating CoreDNS CPU and `nf_conntrack` UDP slots (`30s` timeout per flow). Mitigate by appending a trailing dot (`api.stripe.com.`), overriding `spec.dnsConfig.options: [{ name: "ndots", value: "2" }]`, or deploying **NodeLocal DNSCache** (`169.254.20.10` with `NOTRACK` iptables rules bypassing `conntrack`).

```bash
kubectl run dns-trace --rm -it --restart=Never --image=nicolaka/netshoot:v0.13 -- \
  dig +search +showsearch api.github.com
```

- **Reference:** DNS for Services and Pods & NodeLocal DNSCache: <https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/>
