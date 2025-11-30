# 🔐 Security & DevSecOps

[← Back to Main](../README.md)

## Table of Contents
- [Secrets Management](#secrets-management)
- [Container Security](#container-security)
- [SSL/TLS Certificates](#ssltls-certificates)
- [Security Scanning](#security-scanning)

---

## Secrets Management

### HashiCorp Vault

```bash
# Login
vault login

# Write secret
vault kv put secret/myapp/config \
    api_key=sk-12345 \
    db_password=s3cr3t

# Read secret
vault kv get secret/myapp/config
vault kv get -field=api_key secret/myapp/config

# List secrets
vault kv list secret/

# Delete secret
vault kv delete secret/myapp/config

# Enable secrets engine
vault secrets enable -path=myapp kv-v2
```

### Kubernetes Secrets with Vault

```yaml
# Using Vault Agent Injector
apiVersion: v1
kind: Pod
metadata:
  annotations:
    vault.hashicorp.com/agent-inject: "true"
    vault.hashicorp.com/role: "myapp"
    vault.hashicorp.com/agent-inject-secret-config: "secret/myapp/config"
spec:
  serviceAccountName: myapp
  containers:
  - name: app
    image: myapp:1.0
```

### SOPS (Secrets OPerationS)

```bash
# Encrypt file with AWS KMS
sops -e -i secrets.yaml

# Encrypt with age key
sops --encrypt --age age1... secrets.yaml > secrets.enc.yaml

# Decrypt
sops -d secrets.enc.yaml

# Edit encrypted file
sops secrets.enc.yaml

# .sops.yaml config
creation_rules:
  - path_regex: .*\.yaml$
    kms: arn:aws:kms:us-east-1:123456789:key/xxx
    age: age1...
```

### External Secrets Operator

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: myapp-secrets
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: myapp-secrets
  data:
    - secretKey: api-key
      remoteRef:
        key: myapp/production
        property: api_key
```

---

## Container Security

### Trivy Scanning

```bash
# Scan image for vulnerabilities
trivy image nginx:latest

# Fail on high/critical
trivy image --exit-code 1 --severity HIGH,CRITICAL nginx:latest

# Scan filesystem
trivy fs /path/to/project

# Scan Kubernetes manifests
trivy config ./k8s/

# Scan running cluster
trivy k8s --report summary cluster

# Generate SBOM
trivy image --format spdx-json -o sbom.json nginx:latest

# Ignore unfixed vulnerabilities
trivy image --ignore-unfixed nginx:latest
```

### CI Integration

```yaml
# GitHub Actions
- name: Trivy Scan
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: 'myapp:${{ github.sha }}'
    format: 'sarif'
    output: 'trivy-results.sarif'
    severity: 'CRITICAL,HIGH'
    exit-code: '1'

- name: Upload Trivy results
  uses: github/codeql-action/upload-sarif@v2
  with:
    sarif_file: 'trivy-results.sarif'
```

### Dockerfile Security

```dockerfile
# ✅ Good practices
FROM node:22-alpine

# Run as non-root
RUN addgroup -S app && adduser -S app -G app
USER app

# Don't store secrets
# Use build secrets instead of ARG/ENV

# Minimal base image
# Use distroless or alpine

# Pin versions
RUN apk add --no-cache curl=8.0.0-r0
```

### Kubernetes Security Context

```yaml
apiVersion: v1
kind: Pod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: app
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
          - ALL
```

---

## SSL/TLS Certificates

### OpenSSL Commands

```bash
# Generate private key
openssl genrsa -out server.key 2048

# Generate CSR
openssl req -new -key server.key -out server.csr

# Generate self-signed certificate
openssl req -x509 -nodes -days 365 \
    -newkey rsa:2048 \
    -keyout server.key \
    -out server.crt

# View certificate details
openssl x509 -in server.crt -text -noout

# Check certificate expiry
openssl x509 -in server.crt -noout -enddate

# Verify certificate chain
openssl verify -CAfile ca.crt server.crt

# Test SSL connection
openssl s_client -connect example.com:443

# Convert PEM to PKCS12
openssl pkcs12 -export \
    -in server.crt \
    -inkey server.key \
    -out server.p12
```

### Let's Encrypt with Certbot

```bash
# Install certbot
apt install certbot python3-certbot-nginx

# Get certificate (nginx)
certbot --nginx -d example.com -d www.example.com

# Get certificate (standalone)
certbot certonly --standalone -d example.com

# Renew certificates
certbot renew --dry-run
certbot renew

# Auto-renewal (cron)
0 0 * * * certbot renew --quiet
```

### cert-manager (Kubernetes)

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: example-com
spec:
  secretName: example-com-tls
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
    - example.com
    - www.example.com
```

---

## Security Scanning

### Dependency Scanning

```bash
# npm audit
npm audit
npm audit fix

# Snyk
snyk test
snyk monitor

# OWASP Dependency Check
dependency-check --project myapp --scan ./
```

### Secret Detection

```bash
# Gitleaks
gitleaks detect --source .
gitleaks protect --staged

# Trufflehog
trufflehog git https://github.com/org/repo

# Pre-commit hook
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0
    hooks:
      - id: gitleaks
```

### SAST (Static Analysis)

```bash
# Semgrep
semgrep --config=auto .

# SonarQube (via CLI)
sonar-scanner \
    -Dsonar.projectKey=myapp \
    -Dsonar.sources=. \
    -Dsonar.host.url=http://sonarqube:9000
```

---

## Security Checklist

- [ ] No secrets in code/env vars
- [ ] Container runs as non-root
- [ ] Read-only filesystem
- [ ] Network policies enabled
- [ ] Resource limits set
- [ ] Security scanning in CI
- [ ] Dependencies updated
- [ ] TLS everywhere
- [ ] Secrets rotated regularly
- [ ] Audit logging enabled

---

[← Back to Main](../README.md) | [Previous: Monitoring](monitoring.md) | [Next: Service Mesh →](service-mesh.md)
