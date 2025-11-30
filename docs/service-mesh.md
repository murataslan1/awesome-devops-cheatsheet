# 🕸️ Service Mesh

[← Back to Main](../README.md)

## Istio vs Linkerd

| Feature | Istio | Linkerd |
|---------|-------|---------|
| Proxy | Envoy (C++) | linkerd2-proxy (Rust) |
| Resource usage | Higher | Lower |
| Complexity | More features | Simpler |
| mTLS | Yes | Yes |
| Traffic management | Advanced | Basic |

---

## Istio

### Installation

```bash
# Install istioctl
curl -L https://istio.io/downloadIstio | sh -
cd istio-*
export PATH=$PWD/bin:$PATH

# Install with default profile
istioctl install --set profile=default -y

# Enable sidecar injection for namespace
kubectl label namespace default istio-injection=enabled
```

### istioctl Commands

```bash
# Analyze configuration
istioctl analyze

# Check proxy status
istioctl proxy-status

# View proxy config
istioctl proxy-config routes <pod-name>
istioctl proxy-config clusters <pod-name>
istioctl proxy-config listeners <pod-name>

# Debug
istioctl proxy-config log <pod-name> --level debug

# Dashboard
istioctl dashboard kiali
istioctl dashboard jaeger
istioctl dashboard grafana
```

### Traffic Management

#### VirtualService (Routing)

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: my-service
spec:
  hosts:
    - my-service
  http:
    # Canary: 90% to v1, 10% to v2
    - route:
        - destination:
            host: my-service
            subset: v1
          weight: 90
        - destination:
            host: my-service
            subset: v2
          weight: 10
```

#### DestinationRule (Subsets & Policies)

```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: my-service
spec:
  host: my-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        h2UpgradePolicy: UPGRADE
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 30s
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
```

#### Retry & Timeout

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: my-service
spec:
  hosts:
    - my-service
  http:
    - route:
        - destination:
            host: my-service
      timeout: 10s
      retries:
        attempts: 3
        perTryTimeout: 3s
        retryOn: 5xx,reset,connect-failure
```

### mTLS

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
```

---

## Linkerd

### Installation

```bash
# Install CLI
curl -sL https://run.linkerd.io/install | sh
export PATH=$PATH:$HOME/.linkerd2/bin

# Check prerequisites
linkerd check --pre

# Install control plane
linkerd install --crds | kubectl apply -f -
linkerd install | kubectl apply -f -

# Verify
linkerd check

# Install viz extension
linkerd viz install | kubectl apply -f -
```

### Commands

```bash
# Inject sidecar
kubectl get deploy -o yaml | linkerd inject - | kubectl apply -f -

# Check specific deployment
linkerd check --proxy -n <namespace>

# View dashboard
linkerd viz dashboard

# Live traffic
linkerd viz tap deploy/my-app

# Top traffic
linkerd viz top deploy/my-app

# Service stats
linkerd viz stat deploy -n production

# Routes stats
linkerd viz routes deploy/my-app
```

### Traffic Split (Canary)

```yaml
apiVersion: split.smi-spec.io/v1alpha1
kind: TrafficSplit
metadata:
  name: my-app-split
spec:
  service: my-app
  backends:
    - service: my-app-v1
      weight: 900m  # 90%
    - service: my-app-v2
      weight: 100m  # 10%
```

### Service Profiles (Retry/Timeout)

```yaml
apiVersion: linkerd.io/v1alpha2
kind: ServiceProfile
metadata:
  name: my-app.default.svc.cluster.local
spec:
  routes:
    - name: GET /api/users
      condition:
        method: GET
        pathRegex: /api/users
      isRetryable: true
      timeout: 10s
```

---

## Debugging

### Istio

```bash
# Check sidecar injection
kubectl get pod -o jsonpath='{.spec.containers[*].name}'

# View Envoy config
istioctl proxy-config all <pod-name> -o json

# Check certificate
istioctl proxy-config secret <pod-name>

# Kiali service graph
istioctl dashboard kiali
```

### Linkerd

```bash
# Check proxy
linkerd viz stat deploy/my-app

# Live request tap
linkerd viz tap deploy/my-app --to deploy/other-app

# Debug container
linkerd diagnostics proxy-metrics <pod-name>
```

---

[← Back to Main](../README.md) | [Previous: Security](security.md) | [Next: Cloud CLI →](cloud-cli.md)
