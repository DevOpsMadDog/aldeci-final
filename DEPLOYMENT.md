# ALDECI-FINAL Deployment Guide

This guide covers all deployment options for ALDECI-FINAL including Docker, Kubernetes, and cloud platforms.

## Table of Contents
1. [Quick Start with Docker](#quick-start-with-docker)
2. [Docker Compose Deployments](#docker-compose-deployments)
3. [Kubernetes Deployment](#kubernetes-deployment)
4. [Cloud Deployments](#cloud-deployments)
5. [CI/CD Integration](#cicd-integration)
6. [Infrastructure as Code](#infrastructure-as-code)

---

## Quick Start with Docker

### Using the Main Dockerfile

The simplest way to run ALDECI is using the provided Dockerfile:

```bash
# Build the image
docker build -t aldeci:latest .

# Run the container
docker run -p 8000:8000 \
  -e FIXOPS_API_TOKEN=your-token-here \
  -v $(pwd)/data:/app/data \
  aldeci:latest
```

Access the API at http://localhost:8000

### API Documentation
Once running, visit:
- API docs: http://localhost:8000/docs
- Health check: http://localhost:8000/api/v1/health

---

## Docker Compose Deployments

### Available Compose Files

ALDECI-FINAL includes three Docker Compose configurations:

1. **docker-compose.demo.yml** - Demo mode with OpenTelemetry collector
2. **docker-compose.enterprise.yml** - Enterprise mode with ChromaDB (requires Dockerfile.enterprise)
3. **docker-compose.vc-demo.yml** - VC demo configuration

### Demo Mode (Recommended for Testing)

**Note**: The demo compose file references some optional components. For a minimal setup, use the main Dockerfile instead.

```bash
# Start demo environment
docker compose -f docker-compose.demo.yml up

# Access services
# - API: http://localhost:8000
# - Dashboard: http://localhost:8080 (if ui/dashboard exists)
```

**Requirements for full demo mode**:
- `config/otel-collector-demo.yaml` - OpenTelemetry collector config
- `scripts/graph_worker.py` - Graph processing worker (optional)
- `ui/dashboard` - Dashboard files (optional, frontend not included)

### Enterprise Mode

**Note**: Enterprise mode requires additional setup:

```bash
# Create Dockerfile.enterprise (or use main Dockerfile)
cp Dockerfile Dockerfile.enterprise

# Start enterprise environment
docker compose -f docker-compose.enterprise.yml up
```

**Enterprise features**:
- ChromaDB vector store for semantic search
- Persistent data volumes
- Advanced analytics and processing

---

## Kubernetes Deployment

ALDECI includes complete Kubernetes manifests in `deployment-packs/kubernetes/`.

### Quick Deploy

```bash
cd deployment-packs/kubernetes

# Create namespace
kubectl apply -f manifests/namespace.yaml

# Create secrets (update with your values first)
kubectl apply -f manifests/secret.yaml

# Deploy all components
kubectl apply -f manifests/

# Check deployment
kubectl get pods -n fixops
```

### Components Deployed

- **Backend API**: Main ALDECI service
- **MongoDB**: Data persistence
- **Redis**: Caching layer
- **Ingress**: External access
- **HPA**: Horizontal pod autoscaling
- **RBAC**: Role-based access control

### Customization

Edit `manifests/configmap.yaml` to configure:
- Module enablement
- Thresholds and policies
- External service endpoints

---

## Cloud Deployments

### Azure Deployment

Complete Terraform configuration for Azure:

```bash
cd deployment-packs/azure/terraform

# Initialize Terraform
terraform init

# Review plan
terraform plan

# Deploy
terraform apply
```

**Required Azure resources**:
- Resource Group
- App Service or AKS cluster
- Azure Database for PostgreSQL (optional)
- Azure Key Vault for secrets

### AWS Deployment

Terraform configuration for AWS:

```bash
cd deployment-packs/aws/terraform

# Initialize and deploy
terraform init
terraform plan
terraform apply
```

**Required AWS resources**:
- ECS/EKS cluster
- RDS database (optional)
- Secrets Manager
- Application Load Balancer

### Legacy Terraform (Experimental)

Legacy Terraform configurations are available in `deployment/terraform/legacy/`:

⚠️ **WARNING**: These are experimental configurations from the WIP directory. Review and test before production use.

```bash
cd deployment/terraform/legacy

# Review the README
cat README.md

# Validate configuration
terraform validate

# Use with caution
terraform plan
```

---

## CI/CD Integration

### GitHub Actions Workflows

ALDECI includes comprehensive CI/CD workflows in `.github/workflows/`:

#### Available Workflows

1. **ci.yml** - Basic CI pipeline
   - Python setup and dependency installation
   - Linting and type checking
   - Unit tests

2. **fixops-ci.yml** - ALDECI-specific CI
   - API integration tests
   - CLI command validation
   - Pipeline execution tests

3. **qa.yml** - Quality assurance
   - Code coverage (≥54% target)
   - Security scanning
   - Dependency audits

4. **provenance.yml** - Build provenance
   - SLSA provenance generation
   - Artifact signing

5. **release-sign.yml** - Release signing
   - GPG signing of releases
   - Checksum generation

6. **repro-verify.yml** - Reproducibility verification
   - Build reproducibility checks

### Workflow Configuration

Most workflows require secrets to be configured in your GitHub repository:

```yaml
# Required secrets
FIXOPS_API_TOKEN: API authentication token
OPENAI_API_KEY: OpenAI API key (optional)
ANTHROPIC_API_KEY: Anthropic API key (optional)
GOOGLE_API_KEY: Google API key (optional)
GPG_PRIVATE_KEY: For signing (release workflows)
```

### Running CI Locally

```bash
# Install dependencies
pip install -r requirements.txt

# Run linting
ruff check .

# Run type checking (if mypy configured)
mypy .

# Run tests
pytest

# Run demo to verify
python -m core.cli demo --mode demo
```

---

## Infrastructure as Code

### IaC Posture Evaluation

ALDECI includes an IaC posture evaluation module (`core/iac.py`) that analyzes infrastructure configurations:

```bash
# Analyze Terraform plan
terraform plan -out=plan.out
terraform show -json plan.out > tfplan.json

# Feed to ALDECI
python -m core.cli run \
  --overlay config/fixops.overlay.yml \
  --enable iac_posture \
  --design artefacts/design.csv \
  --sbom artefacts/sbom.json \
  --output out/pipeline.json
```

### Supported IaC Formats

- Terraform JSON plans
- CloudFormation templates
- Kubernetes manifests
- Azure ARM templates

---

## Environment Variables

### Required Variables

```bash
# API Authentication
export FIXOPS_API_TOKEN="your-secure-token"

# Optional: LLM API Keys
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="sk-ant-..."
export GOOGLE_API_KEY="..."

# Optional: External Services
export FIXOPS_JIRA_TOKEN="..."
export FIXOPS_CONFLUENCE_TOKEN="..."
export FIXOPS_SLACK_WEBHOOK="..."

# Optional: Telemetry
export FIXOPS_DISABLE_TELEMETRY=1  # Disable if no collector
export OTEL_EXPORTER_OTLP_ENDPOINT="http://collector:4318"
```

### Configuration Files

Main configuration: `config/fixops.overlay.yml`

```yaml
mode: demo  # or enterprise

module_matrix:
  guardrails:
    enabled: true
  compliance:
    enabled: true
  iac_posture:
    enabled: true
  llm_consensus:
    enabled: true
```

---

## Deployment Checklist

### Pre-Deployment

- [ ] Review and update `config/fixops.overlay.yml`
- [ ] Set required environment variables
- [ ] Create `.env` file from `.env.example`
- [ ] Review security settings (API tokens, secrets)
- [ ] Test locally with `python -m core.cli demo --mode demo`

### Docker Deployment

- [ ] Build Docker image: `docker build -t aldeci:latest .`
- [ ] Test container locally
- [ ] Push to container registry
- [ ] Deploy to target environment

### Kubernetes Deployment

- [ ] Update `manifests/secret.yaml` with real secrets
- [ ] Update `manifests/configmap.yaml` with configuration
- [ ] Apply namespace and RBAC
- [ ] Deploy services
- [ ] Configure ingress/load balancer
- [ ] Verify health checks

### Cloud Deployment

- [ ] Review Terraform variables
- [ ] Create `terraform.tfvars` with your values
- [ ] Run `terraform plan` and review
- [ ] Apply Terraform configuration
- [ ] Configure DNS and SSL certificates
- [ ] Set up monitoring and alerts

---

## Troubleshooting

### Docker Issues

**Problem**: Container fails to start
```bash
# Check logs
docker logs <container-id>

# Verify environment variables
docker exec <container-id> env | grep FIXOPS
```

**Problem**: Permission denied errors
```bash
# Fix data directory permissions
chmod -R 755 data/
```

### Kubernetes Issues

**Problem**: Pods not starting
```bash
# Check pod status
kubectl describe pod <pod-name> -n fixops

# Check logs
kubectl logs <pod-name> -n fixops
```

**Problem**: Service not accessible
```bash
# Check service
kubectl get svc -n fixops

# Port forward for testing
kubectl port-forward svc/fixops-api 8000:8000 -n fixops
```

### CI/CD Issues

**Problem**: Workflows failing
- Check required secrets are configured
- Verify Python version matches (3.11)
- Review workflow logs in GitHub Actions

---

## Support and Documentation

- **Main README**: `README.md` - Installation and usage
- **Architecture**: `ARCHITECTURE.md` - System design
- **API Documentation**: http://localhost:8000/docs (when running)
- **Module Documentation**: See individual module files in `core/`

---

## Production Recommendations

1. **Security**
   - Use strong API tokens
   - Enable HTTPS/TLS
   - Rotate secrets regularly
   - Use secret management (Vault, AWS Secrets Manager, etc.)

2. **Scalability**
   - Use Kubernetes HPA for auto-scaling
   - Configure resource limits
   - Use external databases (MongoDB, PostgreSQL)
   - Enable caching (Redis)

3. **Monitoring**
   - Configure OpenTelemetry collector
   - Set up Prometheus metrics
   - Enable structured logging
   - Configure health check endpoints

4. **Backup**
   - Regular database backups
   - Evidence bundle retention (7 years for compliance)
   - Configuration version control

5. **Updates**
   - Test updates in staging first
   - Review CHANGELOG for breaking changes
   - Run full test suite before deploying
   - Have rollback plan ready

---

## Quick Reference

### Start API Locally
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn apps.api.app:app --reload
```

### Run CLI Demo
```bash
python -m core.cli demo --mode demo
```

### Build Docker Image
```bash
docker build -t aldeci:latest .
```

### Deploy to Kubernetes
```bash
kubectl apply -f deployment-packs/kubernetes/manifests/
```

### Deploy to Azure
```bash
cd deployment-packs/azure/terraform && terraform apply
```

---

For more detailed information, see the deployment pack READMEs in `deployment-packs/`.
