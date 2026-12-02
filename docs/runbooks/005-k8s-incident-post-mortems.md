# Runbook 005: Kubernetes Incident Post-Mortems & Chaos Diagnostics

- **Corresponding Handbook:** [Month 5 — Kubernetes Resilience, Scaling & Troubleshooting](../../syllabus/month-05.md)
- **Author:** `<!-- TODO: Student Name / GitHub Handle -->`
- **Cluster Version:** `Kubernetes v1.36+`

> **Human-Authored Troubleshooting Rule (`AGENTS.md` Rule 4):** You must diagnose all 5 chaos incidents and author every Root Cause Analysis (RCA) yourself using **read-only** inspection commands (`kubectl`, `crictl`, `ss`, `dig`, `journalctl`, `dmesg`). AI assistants may lint Markdown or format Mermaid diagrams, but must never write your RCA narrative or solve the broken cluster for you.

---

## 1. Diagnostic Decision Trees (`kubectl` & Node Triage Flows)

```mermaid
flowchart TD
  A["Workload / Cluster Incident"] --> B{"Primary Symptom?"}
  B -->|"Pod Pending"| C["kubectl describe pod: Check NodeResourcesFit, Taints, Affinity & PVCs"]
  B -->|"OOMKilled (Exit 137) / Restarts"| D["kubectl logs --previous, dmesg -T & /proc/pid/oom_score_adj"]
  B -->|"HPA Unknown / Scale Blocked"| E["kubectl describe hpa,rs,resourcequota & metrics-server"]
  B -->|"Node Drain Hung / 502s"| F["kubectl get pdb,endpointslices & inspect preStop / PodDisruptionBudget"]
  B -->|"DNS / Packet Drops"| G["ss -tulpen, dig +search, nf_conntrack_count & NetworkPolicy"]
```

---

## 2. Incident 1: `kube-scheduler` Filter Rejection & Taint Eviction Loop

- **Date / Severity:** `<!-- TODO: YYYY-MM-DD / SEV-2 -->`

### 2.1 Observed Symptoms & Read-Only Diagnostic Commands

```bash
# TODO: Record exact read-only commands run (e.g., kubectl get pods -o wide, kubectl describe pod)
```

### 2.2 Human-Authored Root Cause Analysis

<!-- TODO: Explain which Filter plugin rejected the Pod or which NoExecute taint triggered eviction. -->

### 2.3 Remediation & Prevention Control

<!-- TODO: Document fix and admission/CI prevention control. -->

---

## 3. Incident 2: `livenessProbe` Death Spiral Under CFS CPU Throttling

- **Date / Severity:** `<!-- TODO: YYYY-MM-DD / SEV-1 -->`

### 3.1 Observed Symptoms & Read-Only Diagnostic Commands

```bash
# TODO: Record kubectl describe pod, cpu.stat nr_throttled, and previous container logs
```

### 3.2 Human-Authored Root Cause Analysis

<!-- TODO: Explain interaction between startup latency, CPU limit throttling, and livenessProbe failureThreshold. -->

### 3.3 Remediation & Prevention Control

<!-- TODO -->

---

## 4. Incident 3: `BestEffort` / `Burstable` OOM-Kill Domino (`Exit 137`)

- **Date / Severity:** `<!-- TODO: YYYY-MM-DD / SEV-1 -->`

### 4.1 Observed Symptoms & Read-Only Diagnostic Commands

```bash
# TODO: Record Exit Code 137, oom_score_adj, dmesg -T Out of memory, and kubelet eviction events
```

### 4.2 Human-Authored Root Cause Analysis

<!-- TODO: Explain how QoS class and oom_score_adj determined kill order under node memory pressure. -->

### 4.3 Remediation & Prevention Control

<!-- TODO -->

---

## 5. Incident 4: `HPA v2` `<unknown>` Metrics & `ResourceQuota` Starvation

- **Date / Severity:** `<!-- TODO: YYYY-MM-DD / SEV-2 -->`

### 5.1 Observed Symptoms & Read-Only Diagnostic Commands

```bash
# TODO: Record kubectl describe hpa, kubectl describe rs, and kubectl describe resourcequota
```

### 5.2 Human-Authored Root Cause Analysis

<!-- TODO: Explain why HPA reported <unknown> or why ReplicaSet FailedCreate occurred under ResourceQuota. -->

### 5.3 Remediation & Prevention Control

<!-- TODO -->

---

## 6. Incident 5: `PodDisruptionBudget` Drain Deadlock & `conntrack`/DNS Blackhole

- **Date / Severity:** `<!-- TODO: YYYY-MM-DD / SEV-1 -->`

### 6.1 Observed Symptoms & Read-Only Diagnostic Commands

```bash
# TODO: Record kubectl get pdb, kubectl drain dry-run errors, dig +search, and nf_conntrack_count
```

### 6.2 Human-Authored Root Cause Analysis

<!-- TODO: Explain disruptionsAllowed=0 mechanics and packet/DNS drop root cause. -->

### 6.3 Remediation & Prevention Control

<!-- TODO -->

---

## 7. Blameless Post-Mortem Action Items & Acceptance Checklist

| Action Item | Priority | Prevention Mechanism (Checkov / OPA / PSA) | Owner | Status |
| :--- | :--- | :--- | :--- | :--- |
| `<!-- TODO -->` | `P1` | `<!-- TODO -->` | `<!-- TODO -->` | `Open` |

- [ ] All 5 chaos incidents diagnosed independently using read-only commands.
- [ ] Every RCA explains the exact kernel, scheduler, or API mechanism (no superficial one-liners).
- [ ] Prevention controls map cleanly to CI policy checks or Kubernetes admission rules.
