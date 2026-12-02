# Month 3 — Chapter 1: Level-Triggered Reconciliation & Informer Loops

- **Parent Volume:** [Month 3 Handbook Index](../month-03.md)
- **Mandatory Deliverable:** [Architecture 003: K8s Control Plane & Networking](../../docs/architecture/003-k8s-control-plane-and-networking.md)

---

## 1. Learning Objectives

1. **Trace the Informer -> DeltaFIFO -> Workqueue Loop:** Explain how Kubernetes controllers avoid hammering `etcd` by maintaining in-memory `Indexer` caches fed by HTTP/2 `List-Watch` streams.
2. **Contrast Level-Triggered vs. Edge-Triggered Control:** Understand why reconciling *current desired vs. observed state* survives dropped watch events without permanent cluster drift.
3. **Prevent `410 Gone` Relist Storms:** Explain how `allowWatchBookmarks=true` advances `resourceVersion` even on quiet watch filters.

---

## 2. Core Concepts & Control Loop Mechanics

Kubernetes is not an imperative command script ("create Pod A, then attach IP B"). Every controller inside `kube-controller-manager` and custom operators implements the **Informer -> Reflector -> DeltaFIFO -> Workqueue -> Level-Triggered Reconciler** loop:

```mermaid
sequenceDiagram
  participant API as kube-apiserver
  participant REF as Reflector (List-Watch)
  participant CACHE as Informer Indexer Cache
  participant WQ as Rate-Limited Workqueue
  participant WORKER as Controller Worker

  REF->>API: GET /pods (LIST -> resourceVersion=500)
  API-->>REF: Snapshot + resourceVersion=500
  REF->>API: GET /pods?watch=true&resourceVersion=500&allowWatchBookmarks=true
  API-->>REF: Stream ADDED / MODIFIED / BOOKMARK
  REF->>CACHE: Update local Indexer cache + enqueue "ns/name"
  WORKER->>WQ: Pop key "ns/name"
  WORKER->>CACHE: Read current Desired vs Observed state
  WORKER->>API: Idempotent PATCH / POST to converge state
```

1. **Reflector (`List-Watch`):** Performs an initial `LIST` against `kube-apiserver` (recording the monotonic `etcd` `resourceVersion`), then opens a chunked HTTP/2 `WATCH` stream starting from that revision.
2. **Thread-Safe `Indexer` Cache & `DeltaFIFO`:** Stores deserialized objects in local controller RAM—eliminating repetitive `etcd` reads—and pushes state transitions (`Added`, `Updated`, `Deleted`) into `DeltaFIFO`.
3. **Rate-Limited Workqueue:** Extracts *only* the string key `"namespace/name"` onto a deduplicating workqueue. If a Pod updates 5 times while workers are busy, `"production/orders-api-7f8b"` is queued once.
4. **Level-Triggered Reconciliation:** A worker pops `"namespace/name"`, reads the **current desired state** from local cache, compares it against **actual observed state**, and performs idempotent API writes until they converge. Because it evaluates *current state* rather than replaying individual historical events, dropped watch connections resync cleanly without permanent drift.
5. **Why `allowWatchBookmarks=true` Prevents `410 Gone` Storms:** `etcd` compacts old revisions periodically. If a quiet watch filter sees zero matching events for an hour and disconnects, reconnecting at an ancient `resourceVersion` fails with `410 Gone`, forcing an expensive full `LIST`. Watch bookmarks periodically emit synthetic `BOOKMARK` events advancing `resourceVersion` cleanly.

- **Best Practice:** Always watch via SharedInformers with label/field selectors rather than polling `LIST` in a loop.
- **Reference:** Kubernetes Controllers & Informers: <https://kubernetes.io/docs/concepts/architecture/controller/>
