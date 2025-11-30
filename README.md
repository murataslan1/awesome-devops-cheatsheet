<div align="center">

# 🚀 The 2025 DevOps Field Manual

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/murataslan1/awesome-devops-cheatsheet?style=social)](https://github.com/murataslan1/awesome-devops-cheatsheet/stargazers)

**A comprehensive, production-ready DevOps reference for Docker, Kubernetes, Terraform, CI/CD, and Cloud-Native Infrastructure.**

*Updated for Kubernetes v1.31, Terraform v1.10, Docker Engine v27.x*

<img src="https://skillicons.dev/icons?i=docker,kubernetes,terraform,ansible,linux,git,github,gitlab,jenkins,prometheus,grafana,aws,azure,gcp&perline=7" />

[Docker](#-docker) • [Kubernetes](#-kubernetes) • [Helm](#-helm) • [Terraform](#-terraform) • [Ansible](#-ansible) • [Linux](#-linux) • [Git](#-git) • [CI/CD](#-cicd) • [Monitoring](#-monitoring) • [Security](#-security)

</div>

---

## 📑 Table of Contents

| Section | Description | Status |
|---------|-------------|--------|
| [🐳 Docker](docs/docker.md) | BuildKit, Multi-stage builds, Security | ✅ Updated 2025 |
| [☸️ Kubernetes](docs/kubernetes.md) | v1.31 features, NetworkPolicies, HPA | ✅ Updated 2025 |
| [⎈ Helm](docs/helm.md) | Charts, Dependencies, Production workflows | ✅ Updated 2025 |
| [🏗️ Terraform](docs/terraform.md) | v1.10 ephemeral values, State management | ✅ Updated 2025 |
| [📜 Ansible](docs/ansible.md) | Playbooks, Roles, Best practices | ✅ Updated 2025 |
| [🐧 Linux](docs/linux.md) | Networking, Diagnostics, Administration | ✅ Updated 2025 |
| [📝 Git](docs/git.md) | Trunk-based, GitFlow, Advanced operations | ✅ Updated 2025 |
| [🔄 CI/CD](docs/cicd.md) | GitHub Actions, GitLab CI, Jenkins | ✅ Updated 2025 |
| [📊 Monitoring](docs/monitoring.md) | Prometheus, PromQL, OpenTelemetry | ✅ Updated 2025 |
| [🔐 Security](docs/security.md) | Vault, SOPS, Trivy, DevSecOps | ✅ Updated 2025 |
| [🕸️ Service Mesh](docs/service-mesh.md) | Istio, Linkerd | ✅ Updated 2025 |
| [☁️ Cloud CLI](docs/cloud-cli.md) | AWS, Azure, GCP commands | ✅ Updated 2025 |

---

## ⚡ Quick Reference

### 🐳 Docker Essentials

```bash
# Build with BuildKit (secure secrets)
DOCKER_BUILDKIT=1 docker build --secret id=mysecret,src=secret.txt -t app:1.0 .

# Multi-platform build
docker buildx build --platform linux/amd64,linux/arm64 -t app:1.0 --push .

# Cleanup everything
docker system prune -a --volumes -f
```

### ☸️ Kubernetes Essentials

```bash
# Quick debug pod
kubectl run debug --rm -it --image=nicolaka/netshoot -- bash

# Get all resources in namespace
kubectl get all -n <namespace>

# Watch pod logs
kubectl logs -f <pod> --tail=100

# Port forward
kubectl port-forward svc/my-service 8080:80
```

### 🏗️ Terraform Essentials

```bash
# Init with backend config
terraform init -backend-config=prod.hcl

# Plan and save
terraform plan -out=tfplan

# Apply saved plan
terraform apply tfplan

# Import existing resource
terraform import aws_instance.main i-1234567890
```

### 📊 PromQL Essentials

```promql
# Request rate (per second)
rate(http_requests_total[5m])

# Error rate percentage
sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) * 100

# 99th percentile latency
histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))
```

### ☁️ Cloud CLI Comparison

| Task | AWS | Azure | GCP |
|------|-----|-------|-----|
| Login | `aws configure sso` | `az login` | `gcloud auth login` |
| List VMs | `aws ec2 describe-instances` | `az vm list -o table` | `gcloud compute instances list` |
| Get K8s creds | `aws eks update-kubeconfig --name <cluster>` | `az aks get-credentials -n <cluster>` | `gcloud container clusters get-credentials <cluster>` |

---

## 🚫 Common Anti-Patterns

| Anti-Pattern | Impact | Solution |
|--------------|--------|----------|
| **Root containers** | Security risk | Use `USER` in Dockerfile |
| **`latest` tag** | Non-deterministic deploys | Use semantic versioning |
| **No resource limits** | Noisy neighbor issues | Set `requests` and `limits` |
| **Liveness probe on DB** | Restart storms | Use readiness for dependencies |
| **Secrets in ENV** | Leak in logs/history | Use BuildKit secrets mount |
| **Local Terraform state** | Corruption risk | Use remote backend with locking |

---

## 🆕 What's New in 2025

### Kubernetes v1.31
- ✅ **User Namespaces (GA)** - Container root maps to unprivileged host user
- ✅ **AppArmor Support (Stable)** - Declarative security profiles in Pod spec
- ✅ **Structured Authentication** - Simplified OIDC/webhook config

### Terraform v1.10
- ✅ **Ephemeral Values** - Secrets excluded from state file
- ✅ **Native Testing** - Unit tests in HCL without Terratest

### Docker Engine v27.x
- ✅ **BuildKit Default** - Legacy builder deprecated
- ✅ **Compose v2** - `docker compose` (no hyphen) is standard

---

## 📚 Deep Dive Documentation

Each section contains:
- ✅ Copy-paste ready commands
- ✅ Production-grade YAML/HCL examples
- ✅ Anti-patterns to avoid
- ✅ 2024-2025 feature updates
- ✅ Troubleshooting guides

**Start here:** [Docker Fundamentals](docs/docker.md) → [Kubernetes Architecture](docs/kubernetes.md) → [CI/CD Pipelines](docs/cicd.md)

---

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/add-section`)
3. Commit your changes (`git commit -m 'Add new section'`)
4. Push to the branch (`git push origin feature/add-section`)
5. Open a Pull Request

---

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=murataslan1/awesome-devops-cheatsheet&type=Date)](https://star-history.com/#murataslan1/awesome-devops-cheatsheet&Date)

---

<div align="center">

**If you find this helpful, please ⭐ star this repository!**

Made with ❤️ by [Murat Aslan](https://github.com/murataslan1)

*Based on 62+ technical references and production experience*

</div>
