# 🏗️ Terraform v1.10

[← Back to Main](../README.md)

## Quick Reference

| Command | Purpose |
|---------|---------|
| `terraform init` | Initialize working directory |
| `terraform plan` | Preview changes |
| `terraform apply` | Apply changes |
| `terraform destroy` | Destroy infrastructure |
| `terraform fmt` | Format code |
| `terraform validate` | Validate syntax |
| `terraform state list` | List resources in state |

---

## What's New in v1.10

### Ephemeral Values
Secrets excluded from state file - major security improvement!

```hcl
# Variables can be marked ephemeral
variable "api_token" {
  type      = string
  sensitive = true
  ephemeral = true  # Never written to state
}

# Outputs can also be ephemeral
output "temp_credentials" {
  value     = aws_iam_access_key.temp.secret
  ephemeral = true
}
```

### Native Testing Framework
Unit tests in HCL without external tools.

```hcl
# tests/security_group.tftest.hcl
run "no_public_ingress" {
  command = plan

  assert {
    condition     = !contains(aws_security_group.main.ingress[*].cidr_blocks, ["0.0.0.0/0"])
    error_message = "Security group must not allow public ingress"
  }
}
```

---

## Project Structure

```
infrastructure/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── terraform.tfvars
│   │   └── backend.hcl
│   ├── staging/
│   └── prod/
├── modules/
│   ├── vpc/
│   ├── eks/
│   └── rds/
└── shared/
    └── providers.tf
```

---

## State Management

### Remote Backend (S3 + DynamoDB)

```hcl
# backend.hcl
bucket         = "company-terraform-state"
key            = "prod/infrastructure.tfstate"
region         = "us-east-1"
encrypt        = true
dynamodb_table = "terraform-locks"
```

```bash
# Initialize with backend config
terraform init -backend-config=backend.hcl
```

### State Commands

```bash
# List all resources
terraform state list

# Show specific resource
terraform state show aws_instance.main

# Move resource (rename)
terraform state mv aws_instance.old aws_instance.new

# Remove from state (keep real resource)
terraform state rm aws_instance.orphan

# Import existing resource
terraform import aws_instance.main i-1234567890abcdef0

# Pull remote state locally
terraform state pull > state.json

# Force unlock (emergency only!)
terraform force-unlock <lock-id>
```

---

## Common Patterns

### AWS VPC

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "${var.environment}-vpc"
    Environment = var.environment
  }
}

resource "aws_subnet" "private" {
  count             = length(var.availability_zones)
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(aws_vpc.main.cidr_block, 8, count.index)
  availability_zone = var.availability_zones[count.index]

  tags = {
    Name = "${var.environment}-private-${count.index + 1}"
    Type = "private"
  }
}
```

### AWS Security Group

```hcl
resource "aws_security_group" "web" {
  name        = "${var.environment}-web-sg"
  description = "Security group for web servers"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "HTTPS"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    description = "All outbound"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  lifecycle {
    create_before_destroy = true
  }
}
```

### AWS EKS Cluster

```hcl
resource "aws_eks_cluster" "main" {
  name     = "${var.environment}-cluster"
  role_arn = aws_iam_role.eks_cluster.arn
  version  = "1.31"

  vpc_config {
    subnet_ids              = aws_subnet.private[*].id
    endpoint_private_access = true
    endpoint_public_access  = false
    security_group_ids      = [aws_security_group.eks.id]
  }

  encryption_config {
    provider {
      key_arn = aws_kms_key.eks.arn
    }
    resources = ["secrets"]
  }

  depends_on = [
    aws_iam_role_policy_attachment.eks_cluster_policy
  ]
}
```

---

## Variables & Outputs

### variables.tf

```hcl
variable "environment" {
  description = "Environment name"
  type        = string
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "tags" {
  description = "Common tags for all resources"
  type        = map(string)
  default     = {}
}
```

### outputs.tf

```hcl
output "vpc_id" {
  description = "VPC ID"
  value       = aws_vpc.main.id
}

output "private_subnet_ids" {
  description = "List of private subnet IDs"
  value       = aws_subnet.private[*].id
}

output "cluster_endpoint" {
  description = "EKS cluster endpoint"
  value       = aws_eks_cluster.main.endpoint
  sensitive   = false
}
```

---

## Workspaces

```bash
# List workspaces
terraform workspace list

# Create new workspace
terraform workspace new staging

# Select workspace
terraform workspace select prod

# Show current workspace
terraform workspace show

# Delete workspace
terraform workspace delete staging
```

### Using Workspaces

```hcl
locals {
  env = terraform.workspace

  instance_type = {
    dev     = "t3.micro"
    staging = "t3.small"
    prod    = "t3.large"
  }
}

resource "aws_instance" "main" {
  instance_type = local.instance_type[local.env]
}
```

---

## Best Practices

| Practice | Why |
|----------|-----|
| **Remote state with locking** | Prevents concurrent modifications |
| **State encryption** | Protects sensitive data at rest |
| **Use modules** | Reusability and consistency |
| **Pin provider versions** | Reproducible deployments |
| **Use `terraform fmt`** | Consistent formatting |
| **Validate in CI** | Catch errors early |
| **Plan before apply** | Review changes |
| **Avoid `terraform destroy` in prod** | Use targeted destroys |

---

## Anti-Patterns

| Anti-Pattern | Impact | Solution |
|--------------|--------|----------|
| Local state | Corruption, no locking | Remote backend |
| Hardcoded secrets | Security risk | Use variables + Vault |
| No version constraints | Breaking changes | Pin versions |
| Massive state files | Slow operations | Split into modules |
| No tagging | Cost tracking issues | Enforce tags |

---

[← Back to Main](../README.md) | [Previous: Helm](helm.md) | [Next: Ansible →](ansible.md)
