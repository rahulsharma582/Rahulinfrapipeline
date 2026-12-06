# Azure Infrastructure Pipeline

[![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-Pipeline-0078D7?logo=azuredevops&logoColor=white)](https://azure.microsoft.com/products/devops/)
[![Terraform](https://img.shields.io/badge/Terraform-IaC-623CE4?logo=terraform&logoColor=white)](https://developer.hashicorp.com/terraform)
[![Azure](https://img.shields.io/badge/Microsoft%20Azure-Cloud-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)

A compact learning project demonstrating Terraform-based Azure Resource Group provisioning through an Azure DevOps YAML pipeline.

## What is included

- `main.tf`: AzureRM provider configuration and two Resource Group resources.
- `azure-pipelines.yml`: Azure DevOps pipeline definition for Terraform initialization, planning and applying.
- `.gitignore`: local Terraform artifacts and environment files exclusion.

## Architecture

```mermaid
flowchart LR
  Dev[Developer] --> Repo[Azure Repos / GitHub]
  Repo --> Pipeline[Azure DevOps Pipeline]
  Pipeline --> Init[Terraform Init]
  Init --> Plan[Terraform Plan]
  Plan --> Approval[Review / Approval]
  Approval --> Apply[Terraform Apply]
  Apply --> Azure[Azure Resource Groups]
```

## Prerequisites

- Terraform CLI compatible with the version constraint in `main.tf`
- Azure subscription and permissions to create Resource Groups
- Azure DevOps agent pool matching the configured pool name
- Azure Resource Manager service connection matching the pipeline configuration
- Existing Azure Storage backend resource group, storage account and container

## Run locally

```bash
az login
az account show
terraform init
terraform fmt -check
terraform validate
terraform plan
```

Review the plan before applying:

```bash
terraform apply
```

## Pipeline configuration

The YAML currently references these Azure DevOps resources:

- Agent pool: `pipeline pool`
- Service connection: `devopsconnection`
- State resource group: `rgpipeline`
- State storage account: `stg123pipeline`
- State container: `contpipeline`
- State key: `terraform.tfstate`

Create or update these resources in Azure DevOps before running the pipeline. Do not add credentials or storage access keys to YAML or Git.

## Operational safety

- Review the Terraform plan before any apply.
- Use a protected Azure DevOps Environment with approvals for shared or production subscriptions.
- Prefer workload identity federation or managed identity over long-lived client secrets.
- Keep remote state access restricted and enable storage versioning/soft delete.
- Run this repository as a lab until the pipeline's validation, approval and apply behavior has been verified in your own Azure DevOps project.

## Current scope

This repository is a small Resource Group pipeline example. It does not represent a complete landing zone or production platform deployment.

## License

See repository license information.
