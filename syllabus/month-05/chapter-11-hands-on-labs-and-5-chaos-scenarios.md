# Month 5 — Chapter 11: Hands-On Labs & 5-Scenario Chaos Challenge

- **Parent Volume:** [Month 5 Handbook Index](../month-05.md)
- **Mandatory Deliverable:** [Runbook 005: Kubernetes Incident Post-Mortems](../../docs/runbooks/005-k8s-incident-post-mortems.md)

---

## Labs 1–3: Scheduling, QoS & Scaling Verification
1. **Lab 1 (`kube-scheduler` Topology & Taints):** Taint one `kind` worker (`workload=batch:NoExecute`), deploy a 3-replica Deployment with `topologySpreadConstraints` (`maxSkew: 1`, `DoNotSchedule`), observe `Pending` on the 3rd Pod, then adjust tolerations/`ScheduleAnyway`.
2. **Lab 2 (QoS `oom_score_adj` & Probes):** Deploy `Guaranteed`, `Burstable`, and `BestEffort` Pods on the same worker node; inspect `/proc/<pid>/oom_score_adj` via `crictl` to verify `-997`, `2..999`, and `1000`. Verify failing `/readyz` removes the Pod IP from `EndpointSlices` with `0` restarts.
3. **Lab 3 (`HPA v2`, `PDB` & Safe `kubectl drain`):** Deploy `metrics-server`, `checkout-api` (`Guaranteed`, `ResourceQuota`, `PDB minAvailable: 2`, `HPA v2` 3–6), generate CPU load to observe scale-out, and run `kubectl drain` while polling `/healthz` (`0` failed requests).

---

## Lab 4 (Week 4 Capstone): 5-Scenario Chaos Debugging Challenge

> **Strict Diagnostic-Only Rule (`AGENTS.md` Rule 4):** Diagnose all **5 broken-cluster incidents** independently using **only read-only inspection commands** (`kubectl`, `crictl`, `ss`, `dig`, `dmesg`, `journalctl`). Record every symptom, command log, and Root Cause Analysis yourself in [Runbook 005](../../docs/runbooks/005-k8s-incident-post-mortems.md). Do **not** ask an AI assistant to solve these for you.

- **Chaos Scenario 1 (`Scheduler & Placement Outage`):** A critical workload sits permanently `Pending` despite 50% idle cluster CPU.
  - *Read-Only Starting Commands:* `kubectl describe pod <pod> -n <ns>`, `kubectl describe nodes`, `kubectl get events -n <ns> --sort-by='.lastTimestamp'`, `kubectl get pdb,priorityclass`.
- **Chaos Scenario 2 (`Probe & Throttling Loop`):** A healthy binary repeatedly hits `CrashLoopBackOff` 4 seconds after container creation with `Exit 143` or `137` under mild startup CPU load.
  - *Read-Only Starting Commands:* `kubectl describe pod <pod> -n <ns>`, `kubectl logs <pod> -n <ns> --previous`, `crictl inspect <id>`, and on the worker node inspect `cpu.stat` (`nr_throttled`, `throttled_usec`).
- **Chaos Scenario 3 (`Memory Pressure & OOM Exit 137`):** A service intermittently restarts with `Reason: OOMKilled` (`Exit Code 137`) even though application heap profiling shows `< 24 MiB` used.
  - *Read-Only Starting Commands:* `kubectl get pod <pod> -o jsonpath='{.status.qosClass}'`, `kubectl describe pod <pod>`, `dmesg -T | grep -iE 'oom|killed'`, `cat /proc/<pid>/oom_score_adj`, and `cat /sys/fs/cgroup/.../memory.stat`.
- **Chaos Scenario 4 (`HPA & Quota Deadlock`):** `HPA v2` displays `<unknown>/70%` and refuses to scale past `2` replicas despite `95%` CPU load, while `ReplicaSet` events show `FailedCreate`.
  - *Read-Only Starting Commands:* `kubectl describe hpa -n <ns>`, `kubectl describe rs -n <ns>`, `kubectl describe resourcequota -n <ns>`, `kubectl top pods -n <ns>`, `kubectl get apiservice v1beta1.metrics.k8s.io`.
- **Chaos Scenario 5 (`Drain Deadlock & Packet/DNS Blackhole`):** `kubectl drain` hangs indefinitely with `429` eviction errors while another namespace experiences intermittent `502`s and DNS timeouts.
  - *Read-Only Starting Commands:* `kubectl get pdb -A -o wide`, `kubectl get endpointslices -n <ns>`, `ss -tulpen`, `dig +search +showsearch api.example.com`, `cat /proc/sys/net/netfilter/nf_conntrack_count`, and `journalctl -u kubelet --since '10 minutes ago'`.
