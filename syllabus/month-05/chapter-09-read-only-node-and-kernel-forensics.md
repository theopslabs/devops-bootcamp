# Month 5 — Chapter 9: Read-Only Node & Kernel Diagnostic Forensics

- **Parent Volume:** [Month 5 Handbook Index](../month-05.md)
- **Mandatory Deliverable:** [Runbook 005: Kubernetes Incident Post-Mortems](../../docs/runbooks/005-k8s-incident-post-mortems.md)

---

## 1. Read-Only Forensic Command Reference

Every diagnostic command below is strictly **read-only**—safe to execute during `SEV-1` incidents without mutating cluster state or violating `AGENTS.md` Rule 4:

```bash
# 1. Verify Pod QoS class, container runtime stats, and exact kernel oom_score_adj on the worker node
kubectl get pod -n app-prod -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
crictl stats --output table
PID=$(crictl inspect --output go-template --template '{{.info.pid}}' <container-id>)
cat "/proc/${PID}/oom_score" "/proc/${PID}/oom_score_adj"

# 2. Inspect cgroup v2 memory breakdown (anon vs file page cache vs shmem/tmpfs) and CPU throttling
CGRP=$(awk -F: '{print $3}' "/proc/${PID}/cgroup")
grep -E '^(anon|file|shmem) ' "/sys/fs/cgroup${CGRP}/memory.stat"
cat "/sys/fs/cgroup${CGRP}/cpu.stat"

# 3. Check node kernel OOM events and kubelet PLEG/eviction logs
dmesg -T | grep -iE 'oom|killed process'
journalctl -u kubelet --since "15 minutes ago" --no-pager | grep -iE 'evict|pleg|oom'

# 4. Inspect HPA calculation state, PDB disruptionsAllowed, and ResourceQuota headroom
kubectl describe hpa checkout-api-hpa -n app-prod
kubectl get pdb -n app-prod -o wide
kubectl describe resourcequota prod-compute-quota -n app-prod

# 5. Simulate safe node drain without mutating cluster state
kubectl drain <worker-node> --ignore-daemonsets --delete-emptydir-data --dry-run=client
```
