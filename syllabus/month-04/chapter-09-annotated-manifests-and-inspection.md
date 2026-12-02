# Month 4 — Chapter 9: Annotated Production YAML & Low-Level Inspection

- **Parent Volume:** [Month 4 Handbook Index](../month-04.md)
- **Mandatory Deliverable:** [Architecture 004: Zero-Trust Networking, Gateway API v1, CSI & RBAC](../../docs/architecture/004-zero-trust-networking-and-storage.md)

---

## 1. Annotated `StorageClass`, Headless `Service` & `StatefulSet`

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3-retain-encrypted
provisioner: ebs.csi.aws.com
# NON-DEFAULT: Wait for Pod scheduling before creating zonal EBS volume (avoids AZ affinity deadlocks).
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Retain
allowVolumeExpansion: true
parameters:
  type: gp3
  encrypted: "true"
mountOptions:
  - noatime
---
apiVersion: v1
kind: Service
metadata:
  name: orders-cache-headless
  namespace: app-prod
spec:
  clusterIP: None
  selector:
    app.kubernetes.io/name: orders-cache
  ports:
    - name: redis
      port: 6379
      targetPort: redis
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: orders-cache
  namespace: app-prod
spec:
  serviceName: orders-cache-headless
  replicas: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: orders-cache
  template:
    metadata:
      labels:
        app.kubernetes.io/name: orders-cache
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 999
        runAsGroup: 999
        fsGroup: 999
        fsGroupChangePolicy: OnRootMismatch
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: redis
          image: redis:7.4.1-alpine
          ports:
            - name: redis
              containerPort: 6379
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          resources:
            requests:
              cpu: 200m
              memory: 256Mi
            limits:
              cpu: 200m
              memory: 256Mi
          readinessProbe:
            exec:
              command: ["redis-cli", "ping"]
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            exec:
              command: ["redis-cli", "ping"]
            initialDelaySeconds: 10
            periodSeconds: 10
          volumeMounts:
            - name: data
              mountPath: /data
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir:
            sizeLimit: 16Mi
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: gp3-retain-encrypted
        resources:
          requests:
            storage: 5Gi
```

## 2. Annotated `Gateway API v1`, `NetworkPolicy`, PSA & RBAC

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: prod-edge-gateway
  namespace: gateway-infra
spec:
  gatewayClassName: cilium
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: "api.acme.internal"
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: api-acme-tls
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              gateway-access: allowed
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: orders-api-route
  namespace: app-prod
spec:
  parentRefs:
    - name: prod-edge-gateway
      namespace: gateway-infra
      sectionName: https
  hostnames:
    - "api.acme.internal"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /v1/orders
      backendRefs:
        - name: orders-api-v1
          port: 80
          weight: 95
        - name: orders-api-v2
          port: 80
          weight: 5
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: app-prod
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-coredns-egress
  namespace: app-prod
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - { protocol: UDP, port: 53 }
        - { protocol: TCP, port: 53 }
---
apiVersion: v1
kind: Namespace
metadata:
  name: app-prod
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
    gateway-access: allowed
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: orders-config-reader
  namespace: app-prod
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    resourceNames: ["orders-api-config-v1"]
    verbs: ["get", "watch"]
```

```bash
kubectl get csidrivers,volumeattachments,storageclass
kubectl describe gateway prod-edge-gateway -n gateway-infra
hubble observe --namespace app-prod --verdict DROPPED --last 20
kubectl auth can-i --list --as=system:serviceaccount:app-prod:config-reloader-sa -n app-prod
```
