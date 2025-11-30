# ☸️ Kubernetes v1.31

[← Back to Main](../README.md)

## Table of Contents
- [kubectl Essentials](#kubectl-essentials)
- [What's New in v1.31](#whats-new-in-v131)
- [Deployments](#deployments)
- [Services & Networking](#services--networking)
- [NetworkPolicies (Zero-Trust)](#networkpolicies-zero-trust)
- [ConfigMaps & Secrets](#configmaps--secrets)
- [Horizontal Pod Autoscaler](#horizontal-pod-autoscaler)
- [Debugging](#debugging)
- [Anti-Patterns](#anti-patterns)

---

## kubectl Essentials

### Context & Configuration

```bash
# View contexts
kubectl config get-contexts

# Switch context
kubectl config use-context prod-cluster

# Set default namespace
kubectl config set-context --current --namespace=prod
```

### Common Operations

```bash
# Get resources
kubectl get pods -A                      # All namespaces
kubectl get pods -o wide                 # More details (node, IP)
kubectl get pods -w                      # Watch mode
kubectl get all -n my-namespace          # All resource types

# Describe & Logs
kubectl describe pod my-pod
kubectl logs -f my-pod --tail=100
kubectl logs -f my-pod -c my-container   # Multi-container pod

# Execute
kubectl exec -it my-pod -- /bin/bash
kubectl exec -it my-pod -c container -- sh

# Port forward
kubectl port-forward svc/my-service 8080:80
kubectl port-forward pod/my-pod 8080:80

# Copy files
kubectl cp my-pod:/path/file ./local-file
kubectl cp ./local-file my-pod:/path/file
```

---

## What's New in v1.31

### User Namespaces (GA)
Remaps container UIDs to unprivileged host UIDs, mitigating container breakout risks.

```yaml
apiVersion: v1
kind: Pod
spec:
  hostUsers: false  # Enable user namespace
```

### AppArmor Support (Stable)
Declarative AppArmor profiles in Pod spec (no more annotations).

```yaml
apiVersion: v1
kind: Pod
spec:
  securityContext:
    appArmorProfile:
      type: RuntimeDefault
```

### Structured Authentication (Beta)
Simplified OIDC/webhook config via files instead of API server flags.

---

## Deployments

### Production-Ready Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: my-app:1.0.0  # Always use specific tags!
        ports:
        - containerPort: 8080
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
        env:
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchLabels:
                  app: my-app
              topologyKey: kubernetes.io/hostname
```

### Deployment Commands

```bash
# Apply
kubectl apply -f deployment.yaml

# Check status
kubectl rollout status deployment/my-app

# View history
kubectl rollout history deployment/my-app

# Rollback
kubectl rollout undo deployment/my-app
kubectl rollout undo deployment/my-app --to-revision=2

# Scale
kubectl scale deployment/my-app --replicas=5

# Update image
kubectl set image deployment/my-app my-app=my-app:2.0.0
```

---

## Services & Networking

### Service Types

```yaml
# ClusterIP (internal only)
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
---
# LoadBalancer (external)
apiVersion: v1
kind: Service
metadata:
  name: my-service-lb
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
```

### Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - app.example.com
    secretName: tls-secret
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80
```

---

## NetworkPolicies (Zero-Trust)

> Default Kubernetes allows all pod-to-pod traffic. **Always implement deny-by-default.**

### Default Deny All

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}  # Applies to all pods
  policyTypes:
  - Ingress
  - Egress
```

### Database Isolation Policy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-isolation
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: postgres-db
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # Allow from frontend pods
  - from:
    - podSelector:
        matchLabels:
          role: frontend-api
    ports:
    - protocol: TCP
      port: 5432
  # Allow from monitoring namespace
  - from:
    - namespaceSelector:
        matchLabels:
          name: monitoring
    ports:
    - protocol: TCP
      port: 5432
  egress:
  # Allow DNS
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: UDP
      port: 53
  # Allow backup server
  - to:
    - ipBlock:
        cidr: 10.20.30.0/24
    ports:
    - protocol: TCP
      port: 443
```

---

## ConfigMaps & Secrets

### ConfigMap

```bash
# From literal
kubectl create configmap my-config --from-literal=key=value

# From file
kubectl create configmap my-config --from-file=config.properties

# From env file
kubectl create configmap my-config --from-env-file=.env
```

### Secrets

```bash
# Generic secret
kubectl create secret generic my-secret --from-literal=password=s3cr3t

# Docker registry secret
kubectl create secret docker-registry regcred \
  --docker-server=registry.example.com \
  --docker-username=user \
  --docker-password=pass

# TLS secret
kubectl create secret tls tls-secret --cert=cert.pem --key=key.pem
```

### Using in Pods

```yaml
spec:
  containers:
  - name: app
    env:
    # From ConfigMap
    - name: CONFIG_VALUE
      valueFrom:
        configMapKeyRef:
          name: my-config
          key: key
    # From Secret
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: my-secret
          key: password
    # Mount as volume
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
  volumes:
  - name: config-volume
    configMap:
      name: my-config
```

### View Secret (decoded)

```bash
kubectl get secret my-secret -o jsonpath='{.data.password}' | base64 -d
```

---

## Horizontal Pod Autoscaler

### HPA v2 with Stabilization

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 3
  maxReplicas: 50
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0    # React immediately
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15              # Double capacity every 15s
    scaleDown:
      stabilizationWindowSeconds: 300  # Wait 5 min before scale down
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60              # Max 10% reduction per minute
```

> **Why stabilization?** Prevents "flapping" where pods scale up/down repeatedly during traffic spikes.

---

## Debugging

### Quick Debug Pod

```bash
# Netshoot (full networking tools)
kubectl run debug --rm -it --image=nicolaka/netshoot -- bash

# Busybox (minimal)
kubectl run debug --rm -it --image=busybox -- sh

# Debug specific pod's network namespace
kubectl debug -it my-pod --image=nicolaka/netshoot --target=my-container
```

### Common Debug Commands

```bash
# View events (sorted by time)
kubectl get events --sort-by='.lastTimestamp'

# Resource usage
kubectl top nodes
kubectl top pods

# Check endpoints
kubectl get endpoints my-service

# DNS debugging
kubectl run dns-test --rm -it --image=busybox -- nslookup my-service
```

---

## Anti-Patterns

| Anti-Pattern | Impact | Solution |
|--------------|--------|----------|
| **No resource limits** | Noisy neighbor, OOM kills | Always set `requests` and `limits` |
| **`latest` tag** | Non-deterministic rollbacks | Use semantic versions or SHA |
| **Liveness on external deps** | Restart storms | Liveness = internal state, Readiness = dependencies |
| **No PodDisruptionBudget** | Downtime during node drain | Set `minAvailable` or `maxUnavailable` |
| **Flat network** | Security risk | Implement NetworkPolicies |
| **Hardcoded replicas** | No auto-scaling | Use HPA |

---

## Quick Reference

| Command | Purpose |
|---------|---------|
| `kubectl apply -f file.yaml` | Create/update resources |
| `kubectl delete -f file.yaml` | Delete resources |
| `kubectl get pods -A` | All pods, all namespaces |
| `kubectl describe pod <name>` | Detailed pod info |
| `kubectl logs -f <pod>` | Stream logs |
| `kubectl exec -it <pod> -- sh` | Shell into pod |
| `kubectl port-forward <pod> 8080:80` | Local port forward |
| `kubectl rollout undo deployment/<name>` | Rollback |

---

[← Back to Main](../README.md) | [Previous: Docker](docker.md) | [Next: Helm →](helm.md)
