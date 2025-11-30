# ☁️ Cloud CLI Reference

[← Back to Main](../README.md)

## Quick Comparison

| Task | AWS CLI | Azure CLI | GCP CLI |
|------|---------|-----------|---------|
| **Login** | `aws configure sso` | `az login` | `gcloud auth login` |
| **List VMs** | `aws ec2 describe-instances` | `az vm list -o table` | `gcloud compute instances list` |
| **K8s Creds** | `aws eks update-kubeconfig --name <cluster>` | `az aks get-credentials -n <cluster>` | `gcloud container clusters get-credentials <cluster>` |
| **Get Secret** | `aws secretsmanager get-secret-value --secret-id <id>` | `az keyvault secret show --name <name> --vault-name <vault>` | `gcloud secrets versions access latest --secret=<name>` |
| **Upload File** | `aws s3 cp file s3://bucket/` | `az storage blob upload -f file -c container -n blob` | `gcloud storage cp file gs://bucket/` |

---

## AWS CLI

### Authentication

```bash
# Configure credentials
aws configure

# SSO login
aws configure sso
aws sso login --profile my-profile

# Use profile
export AWS_PROFILE=my-profile

# Assume role
aws sts assume-role --role-arn arn:aws:iam::123456789:role/MyRole --role-session-name mysession
```

### EC2

```bash
# List instances
aws ec2 describe-instances --query 'Reservations[*].Instances[*].[InstanceId,State.Name,Tags[?Key==`Name`].Value]' --output table

# Start/stop instance
aws ec2 start-instances --instance-ids i-12345
aws ec2 stop-instances --instance-ids i-12345

# Get instance IP
aws ec2 describe-instances --instance-ids i-12345 --query 'Reservations[0].Instances[0].PublicIpAddress' --output text
```

### S3

```bash
# List buckets
aws s3 ls

# List objects
aws s3 ls s3://my-bucket/

# Copy file
aws s3 cp file.txt s3://my-bucket/
aws s3 cp s3://my-bucket/file.txt ./

# Sync directory
aws s3 sync ./local s3://my-bucket/prefix/

# Presigned URL
aws s3 presign s3://my-bucket/file.txt --expires-in 3600
```

### EKS

```bash
# List clusters
aws eks list-clusters

# Update kubeconfig
aws eks update-kubeconfig --name my-cluster --region us-east-1

# Get cluster info
aws eks describe-cluster --name my-cluster
```

### Secrets Manager

```bash
# Get secret
aws secretsmanager get-secret-value --secret-id my-secret --query SecretString --output text

# Create secret
aws secretsmanager create-secret --name my-secret --secret-string '{"key":"value"}'

# Update secret
aws secretsmanager update-secret --secret-id my-secret --secret-string '{"key":"newvalue"}'
```

---

## Azure CLI

### Authentication

```bash
# Interactive login
az login

# Service principal
az login --service-principal -u <app-id> -p <password> --tenant <tenant-id>

# Set subscription
az account set --subscription <subscription-id>
az account list --output table
```

### Virtual Machines

```bash
# List VMs
az vm list -o table

# Start/stop VM
az vm start -g myResourceGroup -n myVM
az vm stop -g myResourceGroup -n myVM

# Get VM IP
az vm list-ip-addresses -g myResourceGroup -n myVM -o table
```

### Storage

```bash
# List storage accounts
az storage account list -o table

# Upload blob
az storage blob upload \
    --account-name mystorageaccount \
    --container-name mycontainer \
    --name myblob \
    --file ./local-file.txt

# Download blob
az storage blob download \
    --account-name mystorageaccount \
    --container-name mycontainer \
    --name myblob \
    --file ./downloaded-file.txt

# Generate SAS token
az storage blob generate-sas \
    --account-name mystorageaccount \
    --container-name mycontainer \
    --name myblob \
    --permissions r \
    --expiry 2024-12-31
```

### AKS

```bash
# List clusters
az aks list -o table

# Get credentials
az aks get-credentials -g myResourceGroup -n myAKSCluster

# Scale cluster
az aks scale -g myResourceGroup -n myAKSCluster --node-count 5
```

### Key Vault

```bash
# List secrets
az keyvault secret list --vault-name myVault -o table

# Get secret
az keyvault secret show --vault-name myVault --name mySecret --query value -o tsv

# Set secret
az keyvault secret set --vault-name myVault --name mySecret --value "my-secret-value"
```

---

## Google Cloud CLI

### Authentication

```bash
# Interactive login
gcloud auth login

# Service account
gcloud auth activate-service-account --key-file=key.json

# Application default credentials
gcloud auth application-default login

# Set project
gcloud config set project my-project
```

### Compute Engine

```bash
# List instances
gcloud compute instances list

# Start/stop instance
gcloud compute instances start my-instance --zone=us-central1-a
gcloud compute instances stop my-instance --zone=us-central1-a

# SSH to instance
gcloud compute ssh my-instance --zone=us-central1-a
```

### Cloud Storage

```bash
# List buckets
gcloud storage ls

# Copy file
gcloud storage cp file.txt gs://my-bucket/
gcloud storage cp gs://my-bucket/file.txt ./

# Sync directory
gcloud storage rsync ./local gs://my-bucket/prefix/

# Signed URL
gcloud storage sign-url gs://my-bucket/file.txt --duration=1h
```

### GKE

```bash
# List clusters
gcloud container clusters list

# Get credentials
gcloud container clusters get-credentials my-cluster --zone us-central1-a

# Resize cluster
gcloud container clusters resize my-cluster --num-nodes=5 --zone us-central1-a
```

### Secret Manager

```bash
# List secrets
gcloud secrets list

# Create secret
echo -n "my-secret-value" | gcloud secrets create my-secret --data-file=-

# Access secret
gcloud secrets versions access latest --secret=my-secret

# Add new version
echo -n "new-value" | gcloud secrets versions add my-secret --data-file=-
```

---

## Common Patterns

### Multi-Cloud Kubernetes Context

```bash
# AWS
aws eks update-kubeconfig --name prod-cluster --alias aws-prod

# Azure
az aks get-credentials -g prod -n prod-cluster
kubectl config rename-context prod-cluster azure-prod

# GCP
gcloud container clusters get-credentials prod-cluster --zone us-central1-a
kubectl config rename-context gke_project_zone_cluster gcp-prod

# Switch context
kubectl config use-context aws-prod
```

---

[← Back to Main](../README.md) | [Previous: Service Mesh](service-mesh.md)
