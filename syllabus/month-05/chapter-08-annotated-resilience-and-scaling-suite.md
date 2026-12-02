# Month 5 — Chapter 8: Annotated Production Resilience & Scaling Suite

- **Parent Volume:** [Month 5 Handbook Index](../month-05.md)
- **Mandatory Deliverable:** [Runbook 005: Kubernetes Incident Post-Mortems](../../docs/runbooks/005-k8s-incident-post-mortems.md)

---

## 1. Production-Grade Annotated Resilience, Scheduling & Scaling Manifests

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: prod-compute-quota
  namespace: app-prod
spec:
  hard:
    # NON-DEFAULT: Sized cleanly above HPA maxReplicas (6) * Guaranteed Pod request (250m / 256Mi).
    pods: "12"
    requests.cpu: "3"
    requests.memory: 3Gi
    limits.cpu: "3"
    limits.memory: 3Gi
---
apiVersion: v1
kind: LimitRange
metadata:
  name: default-container-bounds
  namespace: app-prod
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: 100m
        memory: 128Mi
      default:
        cpu: 250m
        memory: 256Mi
      min:
        cpu: 50m
        memory: 64Mi
      max:
        cpu: "2"
        memory: 2Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout-api
  namespace: app-prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app.kubernetes.io/name: checkout-api
  template:
    metadata:
      labels:
        app.kubernetes.io/name: checkout-api
    spec:
      automountServiceAccountToken: false
      terminationGracePeriodSeconds: 30
      # NON-DEFAULT: Guarantee multi-AZ distribution; never stack all 3 replicas on 1 zone/node.
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: checkout-api
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: checkout-api
      securityContext:
        runAsNonRoot: true
        runAsUser: 65532
        runAsGroup: 65532
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: api
          image: ghcr.io/acme/checkout-api:2.1.0
          ports:
            - name: http
              containerPort: 8080
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          # NON-DEFAULT: Identical requests & limits enforce Guaranteed QoS (oom_score_adj: -997).
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
            limits:
              cpu: 250m
              memory: 256Mi
          startupProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 5
            failureThreshold: 6
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 5
            failureThreshold: 2
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 10
            failureThreshold: 3
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir:
            sizeLimit: 32Mi
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: checkout-api-pdb
  namespace: app-prod
spec:
  # NON-DEFAULT: Leaves disruptionsAllowed >= 1 at 3 replicas so drains never deadlock.
  minAvailable: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: checkout-api
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: checkout-api-hpa
  namespace: app-prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: checkout-api
  minReplicas: 3
  maxReplicas: 6
  metrics:
    - type: ContainerResource
      containerResource:
        name: cpu
        container: api
        target:
          type: Utilization
          averageUtilization: 70
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Pods
          value: 1
          periodSeconds: 60
```
