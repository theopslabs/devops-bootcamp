# Month 5 — Chapter 5: `HPA v2` Calculus, `ContainerResource`, VPA & KEDA

- **Parent Volume:** [Month 5 Handbook Index](../month-05.md)
- **Mandatory Deliverable:** [Runbook 005: Kubernetes Incident Post-Mortems](../../docs/runbooks/005-k8s-incident-post-mortems.md)

---

## 1. Learning Objectives

1. **Compute `HPA v2` Scaling Decisions:** Apply the ceiling ratio formula, `10%` tolerance deadband, and `scaleDown`/`scaleUp` stabilization windows.
2. **Prevent Sidecar Metric Dilution & HPA/VPA Fighting:** Use `ContainerResource` metrics and run VPA in `Off` mode when paired with CPU HPA.

---

## 2. Core Concepts & Autoscaler Matrix

The HPA controller queries `metrics-server` (scraping `kubelet` cAdvisor every `15s`–`60s`) every `15s` and computes:

$$\text{desiredReplicas} = \left\lceil \text{currentReplicas} \times \frac{\text{currentMetricValue}}{\text{desiredMetricValue}} \right\rceil$$

- **`10%` Tolerance Deadband (`--horizontal-pod-autoscaler-tolerance=0.1`):** No scaling occurs if `|ratio - 1.0| <= 0.1`.
- **Stabilization Windows:** `scaleDown` defaults to `300s` (takes the *max* recommendation over 5 minutes to prevent flap); `scaleUp` defaults to `0s` with `selectPolicy: Max` for rapid burst response.
- **Cold-Start & Missing-Pod Guards:** Pods within `--horizontal-pod-autoscaler-initial-readiness-delay=30s` or unready pods whose CPU samples fall inside `--horizontal-pod-autoscaler-cpu-initialization-period=5m` are excluded from scale-up averages so JVM or runtime warm-up spikes do not trigger false-positive replica storms.
- **`Resource` vs. `ContainerResource` Dilution:** Pod-level `type: Resource` sums CPU across *all* containers (including idle Envoy sidecars), diluting `api` saturation below target. Target `type: ContainerResource` (`container: api`) whenever sidecars exist.

| Dimension | `HPA v2` | `VPA` | `KEDA` |
| :--- | :--- | :--- | :--- |
| **Axis** | Replicas (`1..N`) | CPU/Mem `requests`/`limits` | Replicas (`0..N` event-driven) |
| **Disruption** | Zero | Restarts Pods unless `InPlacePodVerticalScaling` enabled | Zero |
| **Rule** | **Never pair CPU `HPA` with `VPA Auto` on CPU**—they oscillate endlessly! | | |

- **Reference:** HPA Algorithm Details: <https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/>
