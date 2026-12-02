# Month 3 Engineering Handbook: Kubernetes Control Plane & Packet-Level Networking

- **Target Stack:** Kubernetes `v1.36+`, `etcd` `v3.5+` (`bbolt` MVCC), `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, `kubelet` + `containerd` CRI, `kube-proxy` (`iptables` / `IPVS` / Cilium eBPF), CoreDNS, `kind`, `checkov`, `trivy`
- **Mandatory Deliverable:** [Architecture 003: Kubernetes Control Plane & Packet-Level Networking](../docs/architecture/003-k8s-control-plane-and-networking.md)
- **Version Matrix:** [Technology Stack & Version-Lock Specifications](../docs/reference/tech-stack-specs.md)

---

## Section 1: System Internals & First Principles

### 1.1 Kubernetes Is a Distributed Level-Triggered Control Plane

Kubernetes is not an imperative container orchestration script. It is a **distributed, eventually consistent state machine** centered on a single persistent ledger (**`etcd`**) fronted exclusively by **`kube-apiserver`**. No worker node (`kubelet`), scheduler (`kube-scheduler`), or controller (`kube-controller-manager`) ever touches `etcd` directly; every state mutation traverses `kube-apiserver`'s HTTP/2 + Protobuf API pipeline.

Every controller inside Kubernetes implements the exact same **Informer -> Reflector -> DeltaFIFO -> Workqueue -> Level-Triggered Reconciler** loop:

1. **Reflector (`List-Watch`):** Performs an initial `LIST` against `kube-apiserver`, recording the exact `etcd` monotonic `resourceVersion`, then opens a long-lived chunked HTTP/2 `WATCH` stream from that revision onward.
2. **Informer & Thread-Safe Cache (`Indexer`):** Stores deserialized objects in local process RAM (eliminating repetitive `etcd` reads) and pushes state transitions (`Added`, `Updated`, `Deleted`) into a `DeltaFIFO` queue.
3. **Rate-Limited Workqueue:** Extracts *only* the string key `"namespace/name"` onto a deduplicating workqueue. If a Pod updates 5 times while workers are busy, `"production/orders-api-7f8b"` is queued once.
4. **Level-Triggered Reconciliation:** A worker pops `"namespace/name"`, reads the **current desired state** from the local cache, compares it against **actual observed state**, and performs idempotent API writes until they converge. Because it evaluates *current state* rather than replaying individual historical events, dropped watch connections resync cleanly without permanent drift.

### 1.2 Control Plane & Packet-Level Topology

```mermaid
sequenceDiagram
  participant CLI as kubectl apply
  participant API as kube-apiserver (AuthN -> RBAC -> Admission)
  participant ETCD as etcd v3.5+ (Raft WAL + bbolt MVCC)
  participant KCM as kube-controller-manager (Informer)
  participant SCHED as kube-scheduler (Filter -> Score)
  participant NODE as Worker kubelet + containerd CRI
  participant KP as kube-proxy (iptables/IPVS)

  CLI->>API: PUT /apis/apps/v1/deployments/orders-api
  API->>ETCD: Raft Propose -> Quorum fsync -> Commit Rev 501
  ETCD-->>API: Watch Event (Deployment Rev 501)
  API-->>KCM: Stream Deployment -> ReplicaSet creates Pod (nodeName="")
  API-->>SCHED: Stream Unscheduled Pod -> Filter/Score -> Bind nodeName="worker-1"
  API-->>NODE: Stream Bound Pod -> CRI RunPodSandbox(pause) + CNI IP + App
  NODE->>API: Update Pod Status Ready=True -> EndpointSlice Updated
  API-->>KP: Stream EndpointSlice -> Program Kernel DNAT / IPVS Hash
```

```text
Worker Node Packet Traversal (Pod A -> ClusterIP 10.96.45.12:80 -> Pod B 10.244.2.18:8080)
[Pod A netns: eth0 10.244.1.9]
       │  SYN dst=10.96.45.12:80
       ▼  (veth pair crosses CLONE_NEWNET boundary into host root netns)
[Host Netfilter PREROUTING / eBPF sockops]
       │  nf_conntrack allocates connection tuple; kube-proxy DNATs VIP -> 10.244.2.18:8080
       ▼  (Host routing / VXLAN / Geneve overlay forwards across worker nodes)
[Pod B netns: eth0 10.244.2.18:8080]
```

---

## Section 2: Weekly Deep-Dive Chapters (Weeks 1–4)

### Week 1: `kube-apiserver` Pipeline, `etcd` Raft Consensus & `bbolt` MVCC

#### 2.1 `kube-apiserver` Request Lifecycle

Every mutating request (`POST`, `PUT`, `PATCH`, `DELETE`) traverses four strict synchronous stages inside `kube-apiserver` before reaching `etcd`:

1. **Authentication:** Verifies X.509 client certificates, OIDC JWTs, or projected `ServiceAccount` tokens (`/var/run/secrets/kubernetes.io/serviceaccount/token`). Unauthenticated callers receive `401 Unauthorized`.
2. **Authorization (RBAC):** Evaluates additive `Role`/`ClusterRole` rules against `(Subject, Verb, APIGroup, Resource, Namespace, ResourceName)`. Missing permissions immediately abort with `403 Forbidden`.
3. **Mutating Admission Webhooks & Built-In Mutators:** Executes sequentially (e.g., `LimitRanger`, `PodSecurity`, external sidecar injectors), modifying the JSON object via JSONPatch.
4. **Object Schema Validation + Validating Admission (`ValidatingAdmissionPolicy` CEL / Webhooks):** Executes **in parallel** after all mutations settle, enforcing Pod Security Admission (`restricted`) and organizational CEL policies. Only after passing every validator does `kube-apiserver` serialize the object to Protobuf (halving CPU and memory allocation compared to JSON for internal control-plane watches) and write to `etcd`. Watch streams also enable **`allowWatchBookmarks: true`**, letting `kube-apiserver` periodically emit synthetic `BOOKMARK` events carrying the latest `resourceVersion` even when watched objects have not changed—preventing `410 Gone` full-`LIST` storms after controller reconnects.

#### 2.1.1 API Priority & Fairness (`APF`) Protection

Because `kube-apiserver` is the single funnel for both critical `kubelet` node heartbeats (`Lease` renewals) and noisy client `LIST` queries, an uncontrolled controller issuing hundreds of unindexed `LIST /pods` calls could exhaust API server goroutines and cause healthy nodes to flip `NotReady`. **API Priority and Fairness (`flowcontrol.apiserver.k8s.io/v1`)** classifies incoming requests via **`FlowSchema`** rules into isolated **`PriorityLevelConfiguration`** queues (`system`, `node-high`, `leader-election`, `workload-low`), applying fair-queuing (`shuffle sharding`) so noisy tenants are queued/throttled (`429 Too Many Requests`) without ever starving `kubelet` heartbeats or `etcd` leader elections.

#### 2.2 `etcd` Raft Consensus Math & `bbolt` MVCC Storage

`etcd` persists cluster state using the **Raft consensus algorithm** backed by an on-disk **`bbolt` (`boltdb`) B+tree** key-value engine:

- **Quorum Formula (`floor(N / 2) + 1`):**

| Members (`N`) | Quorum Required | Tolerated Failures | Production Guidance |
| :--- | :--- | :--- | :--- |
| `1` | `1` | `0` | Local `kind` dev clusters only |
| `2` | `2` | `0` | **Catastrophic anti-pattern:** 2 failure points, 0 fault tolerance (worse than 1!) |
| `3` | `2` | `1` | Standard multi-AZ production (`us-east-1a/b/c`) |
| `5` | `3` | `2` | Large clusters tolerating 1 AZ loss + 1 simultaneous upgrade |

- **WAL `fsync` Latency Sensitivity:** The Raft Leader appends every write to its Write-Ahead Log (`wal/*.wal`) and waits for `fdatasync(2)` on local disk **and** quorum followers before acknowledging `kube-apiserver`. Default `heartbeat-interval` is `100 ms` and `election-timeout` is `1000 ms`. If `fsync` p99 exceeds `25 ms` (common on shared spinning disks or burst-depleted `gp2` EBS), followers miss heartbeats, triggering **Raft leader election storms** that stall all `kubectl` and controller writes cluster-wide.
- **MVCC Revisions & Compaction:** `etcd` never overwrites keys in place; every mutation writes a new key revision (`revision++`), enabling historical `?watch=true&resourceVersion=...` streams. Without periodic auto-compaction (`--auto-compaction-retention=1h`) and `etcdctl defrag`, `bbolt` pages bloat until hitting `--quota-backend-bytes` (default `2 GiB`, hard ceiling `8 GiB`), raising `ALARM: NOSPACE` and locking the cluster into read-only mode.

#### 2.3 Low-Level Inspection & Debugging Lab (Week 1)

```bash
# 1. Inspect every internal kube-apiserver readiness check directly via raw API endpoint
kubectl get --raw='/readyz?verbose'

# 2. Query raw Prometheus metrics exposed by kube-apiserver (watch request latency & etcd fsync)
kubectl get --raw='/metrics' | grep -E 'apiserver_request_duration_seconds|etcd_disk_wal_fsync' | head -n 20

# 3. Inspect etcd Raft leader, DB size, and revision inside a kind/kubeadm control plane
kubectl exec -n kube-system etcd-bootcamp-k8s-control-plane -- \
  etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key endpoint status -w table
```

---

### Week 2: Pod Lifecycle, `pause` Sandbox & Zero-Trust `SecurityContext`

#### 2.1 The `pause` Container & Pod Namespace Mechanics

When `kubelet` receives a Pod bound to its node, it calls `containerd` via CRI `RunPodSandbox`:
1. `containerd` starts `registry.k8s.io/pause:3.10` (a tiny static C binary calling `pause(2)` to sleep forever while reaping zombies).
2. `kubelet` invokes the **CNI plugin**, which creates a `veth` pair, attaches one end inside `pause`'s `CLONE_NEWNET` namespace (`eth0`), and assigns the Pod IP.
3. Every `initContainer` and main `container` created afterward passes `{"type": "network", "path": "/proc/<pause_pid>/ns/net"}` and `ipc` in its OCI `config.json` (`setns(2)`), joining `pause`'s exact network and IPC namespaces. Even if your application container crashes and restarts 20 times, the Pod IP and `eth0` interface remain intact because `pause` stays alive!

#### 2.1.1 `kubelet` PLEG (Pod Lifecycle Event Generator) & CRI Stalls

Internally, `kubelet` runs a **PLEG** loop every `1s` calling CRI `ListPodSandbox` / `ContainerStatus` against `containerd` to detect exited or crashed containers. If disk I/O stalls on the node (e.g., an image pull or OverlayFS copy-up saturates EBS IOPS) so `relist` takes longer than `3 minutes`, `kubelet` marks the node condition `Ready=False` with reason **`PLEG is not healthy`**—preventing `kube-scheduler` from placing new Pods onto an unresponsive runtime daemon.

#### 2.1.2 `kubelet` Image Garbage Collection & Node Pressure Eviction

Worker nodes hold finite OverlayFS disk (`nodefs`) and container image store (`imagefs`). `kubelet`'s ImageManager tracks unused image layers and triggers garbage collection when disk usage hits `imageGCHighThresholdPercent` (default `85%`), pruning least-recently-used images down to `imageGCLowThresholdPercent` (`80%`). If an unpatched container writes unbounded logs to `/var/log/containers` or `emptyDir` without `sizeLimit`, `kubelet` breaches `evictionHard` (`nodefs.available<10%`), transitions the node to `DiskPressure=True`, and forcibly evicts Pods regardless of `PodDisruptionBudget`.

#### 2.2 Container State Machine & Exit Code Forensics

| State / Reason | Exact Subsystem Failing | Diagnostic Meaning |
| :--- | :--- | :--- |
| **`Pending`** | `kube-scheduler` | `Filter` phase rejected all nodes (insufficient `requests`, taint mismatch, unbound PVC) |
| **`ImagePullBackOff`** | `kubelet` -> `containerd` | Invalid tag/digest, missing `imagePullSecrets`, or registry rate limit (`429`) |
| **`CreateContainerConfigError`** | `kubelet` (pre-CRI) | Missing referenced `ConfigMap` or `Secret` key before container creation |
| **`CrashLoopBackOff`** (`Exit 1`) | Application process | Unhandled app exception, bad CLI flag, or failing startup dependency |
| **`CrashLoopBackOff`** (`Exit 127`) | `execve(2)` / OCI | Missing binary or shell in `distroless` image |
| **`CrashLoopBackOff`** (`Exit 137`) | Kernel OOM / `SIGKILL` | `128 + 9`: Exceeded cgroup `memory.max` (`OOMKilled: true`) or `livenessProbe` kill after `SIGTERM` timeout |

#### 2.3 Production-Grade Annotated Zero-Trust `Deployment`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
  namespace: production
  labels:
    app.kubernetes.io/name: orders-api
spec:
  replicas: 3
  # NON-DEFAULT: Retain 5 ReplicaSets in etcd for instant rollback without accumulating hundreds of stale objects.
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      # NON-DEFAULT: Create 1 extra Pod before terminating any healthy Pod (zero capacity drop during rollouts).
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app.kubernetes.io/name: orders-api
  template:
    metadata:
      labels:
        app.kubernetes.io/name: orders-api
    spec:
      # NON-DEFAULT: Disable ServiceAccount JWT projection into /var/run/secrets/kubernetes.io/serviceaccount.
      # Why: Prevents an RCE attacker inside the Pod from querying kube-apiserver with default credentials.
      automountServiceAccountToken: false
      # NON-DEFAULT: Ensure terminationGracePeriodSeconds exceeds preStop sleep + worst-case HTTP request duration.
      terminationGracePeriodSeconds: 30
      securityContext:
        runAsNonRoot: true
        runAsUser: 65532
        runAsGroup: 65532
        fsGroup: 65532
        seccompProfile:
          # NON-DEFAULT: Enforce containerd's RuntimeDefault seccomp-bpf syscall filter on all containers in Pod.
          type: RuntimeDefault
      containers:
        - name: api
          # NON-DEFAULT: Always pin exact semantic version or @sha256 digest (never :latest).
          image: ghcr.io/acme/orders-api:1.4.2
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          # NON-DEFAULT: Explicit requests & limits required for scheduler bin-packing and Guaranteed QoS.
          resources:
            requests:
              cpu: 200m
              memory: 256Mi
            limits:
              cpu: 200m
              memory: 256Mi
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            initialDelaySeconds: 3
            periodSeconds: 5
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            initialDelaySeconds: 10
            periodSeconds: 15
            failureThreshold: 3
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir:
            # NON-DEFAULT: Bound ephemeral scratch disk so runaway temp writes cannot trigger node DiskPressure eviction.
            sizeLimit: 32Mi
```

#### 2.4 Low-Level Inspection & Debugging Lab (Week 2)

```bash
# 1. Inspect CRI sandboxes and containers directly on a node via crictl (bypasses kube-apiserver)
crictl pods
crictl ps -a

# 2. Inspect Pod network namespace sockets and routing table directly via nsenter on node
PID=$(crictl inspect --output go-template --template '{{.info.pid}}' <container-id>)
nsenter --target "${PID}" --net ip addr
nsenter --target "${PID}" --net ss -tulpen
```

---

### Week 3: `kube-proxy` (`iptables`/`IPVS`), `nf_conntrack` & CoreDNS `ndots:5`

#### 2.1 Packet Traversal: `iptables` vs. `IPVS` vs. Cilium eBPF

A Kubernetes `ClusterIP` (`10.96.x.x`, allocated by `kube-apiserver`'s `IPAllocator` bitmap from `--service-cluster-ip-range`) is a **virtual IP** that exists only in kernel forwarding tables maintained by `kube-proxy` on every node (whereas Pod IPs are allocated from per-node `--cluster-cidr` subnets managed by CNI IPAM):

1. **`iptables` Mode (Legacy Default):** `kube-proxy` programs `PREROUTING` -> `KUBE-SERVICES` -> `KUBE-SVC-<hash>` -> `KUBE-SEP-<hash>` chains. Every packet walks a linear list of `KUBE-SVC-*` rules (`O(N)` complexity) using `statistic --mode random --probability 1/k` for load balancing, and inserts a stateful NAT entry into the Linux kernel **`nf_conntrack`** hash table (`DNAT` outgoing, reverse `SNAT` on reply). When updating a single Service in a 10,000-Service cluster, `kube-proxy` calls `iptables-restore` on **the entire rule table**—locking netfilter and burning CPU.
2. **`IPVS` Mode:** Uses Linux Netfilter's `ip_vs` hash table (`O(1)` packet lookup even at 50,000 Services), supports real load-balancing algorithms (`rr` round-robin, `lc` least-connections, `sh` source-hash), and updates individual virtual servers incrementally via netlink rather than reloading an entire `iptables` ruleset.
3. **Cilium eBPF (`kube-proxy` Replacement):** Attaches an eBPF program directly to `connect(2)` / `sendmsg(2)` socket hooks (`cgroup/connect4`). When a Pod connects to `10.96.45.12:80`, the kernel **rewrites the destination IP/port at socket creation time**—bypassing `iptables`, `conntrack` NAT overhead, and per-packet DNAT completely!

**Kernel `nf_conntrack` Sizing Formula:** On nodes running `iptables` or `IPVS`, each tracked connection consumes ~320 bytes of unswappable kernel slab memory. Linux calculates default `nf_conntrack_max` from RAM (`RAM_bytes / 16384 / (64bit ? 2 : 1)`), with hash bucket count `hashsize = nf_conntrack_max / 4`. If `hashsize` is too small relative to `nf_conntrack_max`, linked-list bucket collisions spike softIRQ CPU (`si%` in `top`) during high connection churn.

#### 2.1.1 `KUBE-MARK-MASQ`, SNAT & `externalTrafficPolicy: Local`

When an external `NodePort` or `LoadBalancer` packet arrives at Worker Node A, but the selected backend Pod runs on Worker Node B, `kube-proxy` must rewrite **both** the destination IP (DNAT -> Pod B) **and** the source IP (`KUBE-MARK-MASQ` -> SNAT to Node A's IP) so return traffic routes back through Node A instead of failing asymmetric routing checks. This extra SNAT hop obscures the real client IP and adds cross-node latency. Setting `spec.externalTrafficPolicy: Local` restricts `kube-proxy` on each node to forward **only** to Pods running locally on that same node—preserving client source IP and eliminating cross-node hops, at the cost of uneven traffic distribution if Pods are not evenly spread across nodes.

#### 2.2 CoreDNS Resolution & the `ndots:5` Search-Path Amplification Math

By default, `kubelet` writes `/etc/resolv.conf` inside every Pod with:
```text
nameserver 10.96.0.10
search production.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```
`ndots:5` means: *"If a queried hostname contains fewer than 5 dots, treat it as a relative name and append every `search` suffix **before** querying it as an absolute FQDN."*

Watch what happens when an application calls `s3.us-east-1.amazonaws.com` (**3 dots** < `5`):
1. `s3.us-east-1.amazonaws.com.production.svc.cluster.local` (`NXDOMAIN` A + AAAA)
2. `s3.us-east-1.amazonaws.com.svc.cluster.local` (`NXDOMAIN` A + AAAA)
3. `s3.us-east-1.amazonaws.com.cluster.local` (`NXDOMAIN` A + AAAA)
4. `s3.us-east-1.amazonaws.com.` (`NOERROR` A + AAAA)

Because standard `glibc` issues **both** IPv4 (`A`) and IPv6 (`AAAA`) queries in parallel (`8` UDP packets instead of `2`!), `ndots:5` multiplies external DNS QPS by **4x–5x**, saturating CoreDNS CPU and `nf_conntrack` UDP slots!

**Mitigations:**
- Append a trailing dot (`s3.us-east-1.amazonaws.com.`) in external endpoints, OR
- Override `spec.dnsConfig.options: [{ name: "ndots", value: "2" }]` on Pods calling external APIs, OR
- Enable **NodeLocal DNSCache** (`DaemonSet` listening on link-local `169.254.20.10`), bypassing `conntrack` for UDP DNS via `NOTRACK`.

#### 2.3 Annotated `Service` & `immutable: true` `ConfigMap`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: orders-api-config-v1
  namespace: production
# NON-DEFAULT: Locking immutable: true prevents live kubectl edits from causing silent config drift
# and removes thousands of watch connections from kube-apiserver.
immutable: true
data:
  LOG_FORMAT: "json"
  EXTERNAL_API_HOST: "api.stripe.com."
---
apiVersion: v1
kind: Service
metadata:
  name: orders-api-svc
  namespace: production
  labels:
    app.kubernetes.io/name: orders-api
spec:
  type: ClusterIP
  # NON-DEFAULT: Explicit ClusterIP with None sessionAffinity spreads traffic evenly across scaled replicas.
  sessionAffinity: None
  selector:
    app.kubernetes.io/name: orders-api
  ports:
    - name: http
      port: 80
      targetPort: http
      protocol: TCP
```

#### 2.4 Low-Level Inspection & Debugging Lab (Week 3)

```bash
# 1. Inspect kernel conntrack utilization on a Linux node (watch for count approaching max!)
cat /proc/sys/net/netfilter/nf_conntrack_count
cat /proc/sys/net/netfilter/nf_conntrack_max

# 2. Dump live iptables DNAT rules programmed by kube-proxy for a specific Service
iptables-save -t nat | grep -E 'orders-api-svc|KUBE-SVC-'

# 3. Capture DNS amplification packets live inside a debug container using tcpdump
kubectl debug -it <pod> -n production --image=nicolaka/netshoot:v0.13 --target=api -- \
  tcpdump -nn -i eth0 port 53
```

---

### Week 4: `EndpointSlices`, Termination Race & Ephemeral Debugging

#### 2.1 The Concurrent Pod Termination Race (`502 Bad Gateway`)

When a Deployment rolls out or scales down, two **independent asynchronous loops** fire simultaneously:
1. `kubelet` sends `SIGTERM` to the Pod container (closing its HTTP server immediately if unhandled).
2. `EndpointSlice` controller marks `conditions.ready: false` -> `kube-apiserver` notifies `kube-proxy` across all nodes -> `kube-proxy` deletes the Pod IP from `iptables`/`IPVS`.

Because kernel rule propagation across 50 worker nodes takes `1–3 seconds`, nodes continue forwarding brand-new TCP `SYN` packets to the terminating Pod *after* `SIGTERM` was delivered—causing intermittent `502 Bad Gateway` / `Connection reset by peer` errors during zero-downtime deploys!

**The Fix:** Combine `maxUnavailable: 0` with a `preStop` delay (or application-level `SIGTERM` handler that stops accepting new connections *only after* waiting `5s` for `EndpointSlice` removal to settle while draining in-flight requests inside `terminationGracePeriodSeconds: 30`).

#### 2.1.1 Distributed Leader Election via `coordination.k8s.io/v1` `Lease`

High-availability control planes run 3 replicas of `kube-controller-manager` and `kube-scheduler`, yet **only one active leader** may mutate `ReplicaSets` or bind Pods to avoid split-brain race conditions. Instead of implementing Raft inside every controller, Kubernetes delegates leader election to `etcd`-backed **`Lease`** objects (`kubectl get leases -n kube-system`). The active leader atomically updates `spec.holderIdentity` and `spec.renewTime` every `retryPeriod` (`2s`). Standby replicas watch the `Lease`; if `renewTime + leaseDurationSeconds` (`15s`) expires without renewal (for example, during a control-plane node crash or API timeout), standbys race via optimistic concurrency (`resourceVersion` CAS) to acquire leadership cleanly.

#### 2.2 Low-Level Inspection & Debugging Lab (Week 4)

```bash
# 1. Inspect EndpointSlice ready/serving/terminating condition flags during a rolling update
kubectl get endpointslices -n production -l kubernetes.io/service-name=orders-api-svc -o yaml

# 2. Trace DNS search-path behavior explicitly using dig +search inside netshoot
kubectl run dns-trace --rm -it --restart=Never --image=nicolaka/netshoot:v0.13 -- \
  dig +search +showsearch api.github.com

# 3. Verify kube-apiserver OpenAPI schema docs directly from CLI
kubectl explain deployment.spec.strategy.rollingUpdate
```

---

## Section 3: Production Failure Modes & Edge Cases

### Failure Mode 1: `nf_conntrack` Table Exhaustion Dropping Cluster-Wide Packets

- **Root-Cause Mechanics:** Every `ClusterIP` TCP/UDP flow through `iptables` `kube-proxy` allocates an entry in the node's fixed-size kernel `nf_conntrack` hash table (often capped at `131,072` entries on 4-vCPU nodes). High-QPS microservices calling external APIs without `ndots` tuning generate 8 short-lived UDP DNS flows per HTTP call, each held in `nf_conntrack` for `30s` (`net.netfilter.nf_conntrack_udp_timeout`). Once `nf_conntrack_count == nf_conntrack_max`, the Linux kernel **silently drops new `SYN` and DNS packets**, logging `nf_conntrack: table full, dropping packet` in `dmesg` while Pods appear `Running` and `Ready`.
- **Detection:** `dmesg -T | grep nf_conntrack`, `cat /proc/sys/net/netfilter/nf_conntrack_count`, and Prometheus `node_nf_conntrack_entries / node_nf_conntrack_entries_limit`.
- **Prevention:** Deploy NodeLocal DNSCache (`NOTRACK`), migrate to Cilium eBPF `kube-proxy` replacement, and size `nf_conntrack_max` proportionally to node RAM.

### Failure Mode 2: CoreDNS `ndots:5` Search-Path Amplification Outage

- **Root-Cause Mechanics:** A payment service makes 2,000 external HTTPS calls/sec to `api.partner.com` (2 dots < `ndots:5`). Every connection triggers 4 search domains x 2 record types (`A` + `AAAA`) = **16,000 DNS queries/sec** to CoreDNS instead of 4,000. CoreDNS Pods hit CFS CPU throttling (`nr_throttled` spikes), delaying internal Service DNS lookups cluster-wide and cascading into cross-service `504` timeouts.
- **Detection:** `tcpdump port 53` shows repeated `.svc.cluster.local` `NXDOMAIN` replies for external domains; CoreDNS `coredns_dns_responses_total{rcode="NXDOMAIN"}` spikes.
- **Prevention:** Trailing dot (`api.partner.com.`) on external hostnames, `dnsConfig.options: [{ name: "ndots", value: "2" }]`, and NodeLocal DNSCache.

### Failure Mode 3: `etcd` `fsync` Leader-Election Storm & `NOSPACE` API Freeze

- **Root-Cause Mechanics:** Running `etcd` on network-throttled `gp2` EBS volumes or co-locating noisy log shippers on control-plane disk causes `wal_fsync_duration_seconds` p99 to spike above `50 ms`. Followers miss heartbeats, triggering continuous Raft elections where `kube-apiserver` returns `500 etcdserver: leader changed` or `context deadline exceeded`. Worse, if an automated script creates/deletes thousands of `Events` or `ConfigMaps` without compaction, `etcd` hits its `2 GiB` quota (`mvcc: database space exceeded`), rejecting all cluster writes (`CreateContainer`, `Scale`, `Lease` renewals) until compacted and defragmented.
- **Detection:** `etcdctl alarm list` returns `NOSPACE`; `kubectl get --raw='/metrics'` shows `etcd_disk_wal_fsync_duration_seconds_bucket` > 25 ms.
- **Prevention:** Dedicated NVMe/io2/gp3 (`>= 3,000 IOPS`) volumes for `/var/lib/etcd`, automated compaction + periodic defrag, and avoiding large/high-churn objects in `etcd`.

### Failure Mode 4: Concurrent `EndpointSlice` Removal vs. `SIGTERM` Rollout `502`s

- **Root-Cause Mechanics:** During `kubectl rollout restart`, `kubelet` signals `SIGTERM` to the old Pod immediately while `kube-proxy` on remote worker nodes still holds the old Pod's IP in `iptables` for 1–2 seconds. Incoming requests routed to the terminating Pod hit a closed socket (`ECONNREFUSED`), returning `502 Bad Gateway` to clients.
- **Detection:** Ingress/Gateway logs show transient `502` bursts correlated strictly with `ReplicaSet` scale-down timestamps.
- **Prevention:** Application-level graceful drain delay (`>= 5s`) on `SIGTERM` (or `preStop` sleep) paired with `maxUnavailable: 0`.

---

## Section 4: Hands-On Deep-Dive Labs

> **Zero-Spoilers Rule:** Complete [Architecture 003: Kubernetes Control Plane & Packet-Level Networking](../docs/architecture/003-k8s-control-plane-and-networking.md) **before** writing any Kubernetes YAML.

### Lab 1: Control Plane Admission, `etcd` Raft & Watch Mechanics

- **Prerequisites:** Multi-node `kind` cluster (`1 control-plane`, `2 workers`, Kubernetes `v1.36.0`).
- **Tasks:**
  1. Query `/readyz?verbose` and `/metrics` via `kubectl get --raw` to inspect `apiserver_request_duration_seconds` and `etcd_disk_wal_fsync_duration_seconds`.
  2. Exec into the `etcd` static Pod and run `etcdctl endpoint status -w table` to record Raft leader ID, DB size, and current revision; apply a dummy `ConfigMap` and observe the revision increment by `1`.
  3. Watch raw HTTP/2 `List-Watch` events (`kubectl get pods -A --watch -v=8`) while creating a Pod with an unsatisfiable `nodeSelector`, observing `kube-scheduler`'s `FailedScheduling` event.
- **Verification Criteria:** Documented `etcdctl` revision delta and `-v=8` API request trace in Architecture 003.

### Lab 2: Hardened `Deployment` & `crictl`/`nsenter` Sandbox Inspection

- **Prerequisites:** Lab 1 cluster, `checkov`, `trivy`, `crictl`.
- **Tasks:**
  1. Author a `Deployment` (`replicas: 3`, `maxSurge: 1`, `maxUnavailable: 0`) using a pinned image (e.g., `ghcr.io/stefanprodan/podinfo:6.7.1`) with `automountServiceAccountToken: false`, `runAsNonRoot: true`, numeric UID/GID, `seccompProfile: RuntimeDefault`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]`, bounded `/tmp` `emptyDir`, `requests`/`limits`, and `/readyz` + `/healthz` probes.
  2. On a `kind` worker node (`docker exec -it bootcamp-k8s-worker bash`), use `crictl pods` and `crictl inspect` to locate the `pause` container PID and app container PID, and verify with `ls -l /proc/<pid>/ns/net` that both share the **exact same network namespace inode**.
  3. Run `checkov` and `trivy config` against your manifest.
- **Verification Criteria:** Both `pause` and app container share an identical `net:[inode]`; `checkov` and `trivy config` exit `0`.

### Lab 3: `kube-proxy` NAT, `nf_conntrack` & CoreDNS `ndots:5` Packet Trace

- **Prerequisites:** Lab 2 running Deployment + `nicolaka/netshoot:v0.13`.
- **Tasks:**
  1. Author an `immutable: true` `ConfigMap` and a `ClusterIP` `Service` selecting your Pods; confirm `kubectl patch` on the ConfigMap is rejected by `kube-apiserver`.
  2. From a `kind` worker node, inspect `iptables-save -t nat` (or `ipvsadm -Ln` if IPVS) to locate the exact `KUBE-SVC-*` and `KUBE-SEP-*` DNAT chain for your `ClusterIP` VIP, and record `/proc/sys/net/netfilter/nf_conntrack_count`.
  3. Attach `netshoot` via `kubectl debug` and run `tcpdump -nn -i eth0 port 53` while running `curl -s https://example.com` vs. `curl -s https://example.com.` (trailing dot). Count the exact number of DNS packets generated in both cases!
  4. Override `dnsConfig` with `ndots: "2"` and re-verify packet reduction in `tcpdump`.
- **Verification Criteria:** Captured `tcpdump` proof showing search-path amplification reduction and verified `EndpointSlices`.

### Lab 4 (Week 4 Capstone): Zero-Downtime Rollout & Two-Fault Cluster Triage

- **Prerequisites:** Labs 1–3 complete.
- **Tasks:**
  1. Run a continuous HTTP polling loop against your `ClusterIP` Service while triggering `kubectl set image` / rollout restart; verify `0` non-`200` responses by tuning `maxUnavailable: 0` + graceful drain.
  2. Deploy a broken namespace containing two multi-fault scenarios: (a) `ImagePullBackOff` + invalid entrypoint `CrashLoopBackOff`, and (b) `CreateContainerConfigError` (missing ConfigMap key) + `Service` selector/port mismatch (`endpoints: []`).
  3. Diagnose every fault using **read-only** `kubectl describe`, `kubectl logs --previous`, `kubectl get events`, and `kubectl get endpointslices` commands, document the RCA in Architecture 003, and apply a hardened fix.
- **Verification Criteria:** `0` failed HTTP requests during rolling update; all broken workloads converge to `Ready` and pass `trivy config`.

---

## Section 5: The "Write the Docs" Gate & Engineering Review Rubric

Complete [Architecture 003: Kubernetes Control Plane & Packet-Level Networking](../docs/architecture/003-k8s-control-plane-and-networking.md) before opening any Month 3 PR:

| Review Dimension | Passing Criteria (100% Required) | Automatic Rejection Trigger |
| :--- | :--- | :--- |
| **Control Plane Internals** | Explains `kube-apiserver` admission order, `etcd` Raft quorum (`floor(N/2)+1`) + WAL `fsync` sensitivity, and Informer level-triggered loops. | Explaining `etcd` as "just a database" or recommending 2-node `etcd` clusters. |
| **Packet & DNS Proof** | Captures `iptables`/`IPVS` + `conntrack` observations and proves `ndots:5` search-path amplification reduction. | Unverified Service/DNS claims without `EndpointSlice` or `tcpdump`/`dig` evidence. |
| **Zero-Trust Posture** | Pinned tags, `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `drop: [ALL]`, `seccompProfile: RuntimeDefault`, `automountServiceAccountToken: false`. | Missing `requests`/`limits`, missing probes, or `:latest` tags. |
| **Rollout & Config Safety** | `maxUnavailable: 0` + graceful drain + `immutable: true` ConfigMaps verified under live load. | Mutable ConfigMaps or rollout `502`s left unaddressed. |
