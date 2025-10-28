# Legacy Terraform Configuration

⚠️ **WARNING: This is legacy/experimental infrastructure code from the WIP directory.**

## Status
- **Origin**: WIP/code/enterprise_legacy/terraform
- **Status**: Legacy/Experimental
- **Maintenance**: May require updates and testing before production use

## Description
This directory contains legacy Terraform configurations for deploying ALDECI infrastructure. These configurations were part of the enterprise legacy codebase and may need adaptation for current use.

## Before Using
1. Review all `.tf` files for outdated resource definitions
2. Update provider versions in `versions.tf` (if present)
3. Create `terraform.tfvars` with your specific values
4. Run `terraform validate` to check for syntax errors
5. Test in a non-production environment first

## Recommended Approach
For production deployments, consider using the maintained deployment packs:
- `deployment-packs/azure/terraform/` - Azure deployment (recommended)
- `deployment-packs/aws/terraform/` - AWS deployment
- `deployment-packs/kubernetes/` - Kubernetes manifests

## Required Variables
Check each `.tf` file for required variables. Common requirements:
- Cloud provider credentials
- Resource group/project names
- Network configuration
- Database connection strings
- API keys and secrets

## Support
This legacy code is provided as-is for reference. For production deployments, use the maintained deployment packs in `deployment-packs/`.
