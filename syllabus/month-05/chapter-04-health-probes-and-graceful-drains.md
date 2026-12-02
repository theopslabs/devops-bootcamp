# Month 5 — Chapter 4: Health Probes (`startup`/`readiness`/`liveness`) & Drain Loops

- **Parent Volume:** [Month 5 Handbook Index](../month-05.md)
- **Mandatory Deliverable:** [Runbook 005: Kubernetes Incident Post-Mortems](../../docs/runbooks/005-k8s-incident-post-mortems.md)

---

## 1. Learning Objectives

1. **Model the Probe State Machine:** Trace `startupProbe` -> `readinessProbe` -> `livenessProbe` transitions and compute exact worst-case boot and failure budgets.
2. **Prevent Cascading Probe Storms:** Decouple external database/cache checks from `livenessProbe` so transient dependency blips never restart healthy Pods.

---

## 2. Probe State Machine & Timing Math

```mermaid
stateDiagram-v2
  [*] --> Starting: Container Started
  Starting --> ReadyCheck: startupProbe Succeeds (or omitted)
  Starting --> Killed: startupProbe Exceeds failureThreshold -> Restart
  ReadyCheck --> Serving: readinessProbe Succeeds -> Added to EndpointSlice
  ReadyCheck --> NotServing: readinessProbe Fails -> Removed from EndpointSlice (NO Restart!)
  Serving --> Killed: livenessProbe Fails -> SIGTERM / SIGKILL Restart
```

- **`startupProbe`:** Silences `readinessProbe` and `livenessProbe` until the application finishes slow initialization (`failureThreshold * periodSeconds` = maximum boot budget, e.g., `6 * 5s = 30s`).
- **`readinessProbe`:** Controls `EndpointSlice` traffic membership **without restarting** the container—ideal for checking DB connection pools or cache warmup.
- **`livenessProbe`:** Controls `kubelet` container restarts (`SIGTERM` -> `terminationGracePeriodSeconds` -> `SIGKILL`). It must check **only** local in-process liveness (never PostgreSQL or Redis!). If a 2-second DB failover trips a shared `livenessProbe` (`failureThreshold: 1`), every API Pod restarts simultaneously, hammering the recovering DB on cold start in an infinite crash loop.
- **`grpc` & `httpGet` vs. `exec` Probes:** Prefer lightweight `httpGet` or native `grpc` probes over `exec` shell probes (`["sh", "-c", "..."]`), because `exec` forks a new child process inside the container cgroup every `periodSeconds`, consuming CPU/PIDs and triggering CFS throttling spikes.

- **Reference:** Configure Liveness, Readiness & Startup Probes: <https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/>
