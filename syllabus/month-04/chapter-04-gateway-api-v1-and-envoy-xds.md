# Month 4 — Chapter 4: Gateway API `v1` & Envoy xDS Control Plane

- **Parent Volume:** [Month 4 Handbook Index](../month-04.md)
- **Mandatory Deliverable:** [Architecture 004: Zero-Trust Networking, Gateway API v1, CSI & RBAC](../../docs/architecture/004-zero-trust-networking-and-storage.md)

---

## 1. Learning Objectives

1. **Separate Persona Responsibilities:** Model `GatewayClass` (infra), `Gateway` (platform TLS listeners + `allowedRoutes`), `HTTPRoute` (app routing + canary weights), and `ReferenceGrant` (cross-namespace trust).
2. **Trace Envoy xDS Updates:** Explain how Gateway controllers push `LDS`, `RDS`, `CDS`, and `EDS` Protobuf snapshots over gRPC without dropping active HTTP connections.

---

## 2. Core Concepts & Comparisons

| Capability | Legacy `Ingress` | `Gateway API v1` | Full Service Mesh (`Istio` / `Cilium`) |
| :--- | :--- | :--- | :--- |
| **Multi-Tenant Safety** | Weak (any NS claims hosts) | **Strong** (`allowedRoutes` + `ReferenceGrant`) | Strong (`AuthorizationPolicy`) |
| **Canary / Header Routing** | Vendor annotations only | **Native typed YAML (`weight`, `headers`)** | Native |
| **East-West mTLS** | No | No (edge north-south focus) | **Yes** (automated SPIFFE X.509 mTLS) |
| **Operational Complexity** | Low | Moderate | High |

### How Envoy xDS Updates Without Connection Drops
When you `kubectl apply` an `HTTPRoute`, the Gateway controller watches `HTTPRoute`, `Service`, and `EndpointSlice` objects, compiles them into versioned Protobuf snapshots, and streams them over bidirectional gRPC (**xDS**) to Envoy worker proxies:
- **LDS (Listener Discovery Service):** Configures `:443` sockets and TLS termination contexts.
- **RDS (Route Discovery Service):** Updates HTTP path/header match trees and `95/5` weighted canary splits in memory.
- **CDS (Cluster Discovery Service):** Defines upstream logical backend clusters (`orders-api-v1`, `orders-api-v2`).
- **EDS (Endpoint Discovery Service):** Streams live Ready Pod IPs from `EndpointSlices` directly into Envoy's load-balancing pool—bypassing `kube-proxy` `iptables` NAT completely!

### Cross-Namespace `ReferenceGrant` Boundary
If an `HTTPRoute` in namespace `app-prod` forwards traffic to a `Service` in *another* namespace (`payments`), Gateway API rejects the route (`ResolvedRefs=False`, reason `RefNotPermitted`) unless `payments` explicitly publishes a `ReferenceGrant` permitting `HTTPRoute` objects in `app-prod` to target `Service` objects in `payments`—preventing cross-tenant SSRF.

- **Reference:** Kubernetes Gateway API `v1`: <https://gateway-api.sigs.k8s.io/>
