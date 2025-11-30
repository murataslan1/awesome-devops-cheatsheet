# ⎈ Helm 3

[← Back to Main](../README.md)

## Quick Reference

| Command | Purpose |
|---------|---------|
| `helm repo add <name> <url>` | Add chart repository |
| `helm repo update` | Update repo index |
| `helm search repo <term>` | Search charts |
| `helm install <release> <chart>` | Install chart |
| `helm upgrade --install <release> <chart>` | Install or upgrade (idempotent) |
| `helm uninstall <release>` | Remove release |
| `helm list -A` | List all releases |
| `helm rollback <release> <revision>` | Rollback to revision |

---

## Repository Management

```bash
# Add common repositories
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Update repositories
helm repo update

# Search for charts
helm search repo nginx
helm search repo nginx --versions  # Show all versions
```

---

## Installation & Upgrades

### Basic Install

```bash
# Install with default values
helm install my-release bitnami/nginx

# Install with custom values file
helm install my-release bitnami/nginx -f values.yaml

# Install with inline overrides
helm install my-release bitnami/nginx \
  --set service.type=LoadBalancer \
  --set replicaCount=3

# Install in specific namespace (create if needed)
helm install my-release bitnami/nginx -n production --create-namespace
```

### Production Upgrade Pattern

```bash
# Idempotent install/upgrade with atomic rollback
helm upgrade --install my-release bitnami/nginx \
  -f values.yaml \
  --namespace production \
  --create-namespace \
  --atomic \
  --timeout 5m \
  --wait
```

> `--atomic`: Automatically rolls back if upgrade fails  
> `--wait`: Waits for pods to be ready before marking success

---

## Rollback & History

```bash
# View release history
helm history my-release

# Rollback to previous revision
helm rollback my-release

# Rollback to specific revision
helm rollback my-release 2

# Rollback with wait
helm rollback my-release 2 --wait --timeout 5m
```

---

## Debugging & Dry Run

```bash
# Template rendering (dry-run without cluster)
helm template my-release bitnami/nginx -f values.yaml > rendered.yaml

# Dry-run with cluster validation
helm install my-release bitnami/nginx --dry-run --debug

# Show computed values
helm get values my-release
helm get values my-release --all  # Include defaults

# Show release manifest
helm get manifest my-release
```

### Diff Plugin (Essential!)

```bash
# Install diff plugin
helm plugin install https://github.com/databus23/helm-diff

# Preview changes before upgrade
helm diff upgrade my-release bitnami/nginx -f values.yaml
```

---

## Chart Dependencies

### Chart.yaml

```yaml
apiVersion: v2
name: my-app
version: 1.0.0
dependencies:
  - name: postgresql
    version: "12.x.x"
    repository: https://charts.bitnami.com/bitnami
    condition: postgresql.enabled
  - name: redis
    version: "17.x.x"
    repository: https://charts.bitnami.com/bitnami
    condition: redis.enabled
```

### Dependency Commands

```bash
# Download dependencies
helm dependency update ./my-chart

# List dependencies
helm dependency list ./my-chart

# Rebuild lock file
helm dependency build ./my-chart
```

> Always commit `Chart.lock` to version control for reproducible builds.

---

## Values Best Practices

### values.yaml Structure

```yaml
# values.yaml
replicaCount: 3

image:
  repository: my-app
  tag: "1.0.0"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: app.example.com
      paths:
        - path: /
          pathType: Prefix

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 256Mi

# Feature flags
postgresql:
  enabled: true
redis:
  enabled: false
```

### Environment Overrides

```bash
# Use base + environment-specific values
helm upgrade --install my-release ./my-chart \
  -f values.yaml \
  -f values-production.yaml
```

---

## OCI Registry Support

```bash
# Login to OCI registry
helm registry login registry.example.com

# Push chart to OCI
helm push my-chart-1.0.0.tgz oci://registry.example.com/charts

# Pull from OCI
helm pull oci://registry.example.com/charts/my-chart --version 1.0.0

# Install from OCI
helm install my-release oci://registry.example.com/charts/my-chart --version 1.0.0
```

---

## Hooks

```yaml
# templates/pre-upgrade-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: "{{ .Release.Name }}-db-migrate"
  annotations:
    "helm.sh/hook": pre-upgrade
    "helm.sh/hook-weight": "-5"
    "helm.sh/hook-delete-policy": hook-succeeded
spec:
  template:
    spec:
      containers:
      - name: migrate
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        command: ["./migrate.sh"]
      restartPolicy: Never
```

---

[← Back to Main](../README.md) | [Previous: Kubernetes](kubernetes.md) | [Next: Terraform →](terraform.md)
