# Month 3 — Chapter 9: Immutable `ConfigMaps` & Ephemeral `kubectl debug`

- **Parent Volume:** [Month 3 Handbook Index](../month-03.md)
- **Mandatory Deliverable:** [Architecture 003: K8s Control Plane & Networking](../../docs/architecture/003-k8s-control-plane-and-networking.md)

---

## 1. Learning Objectives

1. **Lock Configuration via `immutable: true`:** Prevent live `kubectl edit` drift and eliminate thousands of unnecessary `kube-apiserver` ConfigMap/Secret watch streams.
2. **Debug Distroless Pods Without Shells (`kubectl debug`):** Attach `nicolaka/netshoot` ephemeral containers sharing the target container's PID and Network namespaces.

---

## 2. Annotated `immutable: true` `ConfigMap` & `ClusterIP` `Service`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: orders-api-config-v1
  namespace: production
# NON-DEFAULT: Rejects live mutations and removes kube-apiserver watch overhead.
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
spec:
  type: ClusterIP
  sessionAffinity: None
  selector:
    app.kubernetes.io/name: orders-api
  ports:
    - name: http
      port: 80
      targetPort: http
```

```bash
# Attach ephemeral netshoot container into distroless Pod namespace
kubectl debug -it <pod-name> -n production --image=nicolaka/netshoot:v0.13 --target=api
```
