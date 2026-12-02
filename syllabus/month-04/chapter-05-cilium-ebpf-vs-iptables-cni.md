# Month 4 — Chapter 5: Cilium eBPF Identity Security vs. `iptables` CNI

- **Parent Volume:** [Month 4 Handbook Index](../month-04.md)
- **Mandatory Deliverable:** [Architecture 004: Zero-Trust Networking, Gateway API v1, CSI & RBAC](../../docs/architecture/004-zero-trust-networking-and-storage.md)

---

## 1. Learning Objectives

1. **Contrast eBPF Security Identities vs. `iptables` Chains:** Explain how Cilium hashes Pod labels into numeric Security Identities for `O(1)` kernel map enforcement at `tc` and `sockops` hooks.
2. **Explain L7 & DNS-Aware Policies (`CiliumNetworkPolicy`):** Trace how `cilium-envoy` enforces HTTP method/path rules and how eBPF intercepts CoreDNS for `toFQDNs`.

---

## 2. Core Concepts & CNI Matrix

| Feature | `kindnet` (Default `kind`) | Calico (`v3.29+`) | Cilium (`v1.16+` eBPF) |
| :--- | :--- | :--- | :--- |
| **`NetworkPolicy` Enforcement** | **None (Ignores silently!)** | L3/L4 (`iptables` or eBPF) | **L3/L4 + L7 HTTP/gRPC + FQDN** |
| **Service Lookup Complexity** | `kube-proxy` `O(N)` | `iptables` `O(N)` or eBPF `O(1)` | **`O(1)` eBPF socket map** |
| **Observability** | None | Flow logs (Enterprise) | **Hubble CLI/UI L3–L7 verdicts** |

### Identity-Based Security & L7 `cilium-envoy` Proxy
Instead of recompiling thousands of IP-based `iptables` rules every time Pods scale up or down, Cilium assigns each unique Pod label-set a **numeric Security Identity** (e.g., `identity=1042` for `app=orders-api`), embeds that identity inside VXLAN/Geneve headers (or IPCache maps), and performs **`O(1)` eBPF hash-map lookups** (`(src_id, dst_id, port, proto) -> ALLOW/DROP`) at the `tc` hook on every Pod's `veth` interface.

When a `CiliumNetworkPolicy` specifies **L7 HTTP/gRPC inspection** (allowing `GET /v1/orders` while returning `403` on `DELETE /v1/orders`), Cilium's eBPF `sockops` program transparently redirects matching sockets through a node-local Envoy proxy (`cilium-envoy`). For **FQDN egress policies** (`toFQDNs: [{ matchName: "api.stripe.com" }]`), Cilium intercepts CoreDNS UDP `53` responses directly in eBPF and dynamically populates kernel CIDR maps with the resolved IPs.

- **Reference:** Cilium eBPF Policy & Hubble: <https://docs.cilium.io/en/stable/security/policy/>
