# Terraform GitHub Lab

Terraform manages the public devops-terraform-lab repository, main branch protection and a webhook. The webhook subscribes to issues and pull_request and is disabled after delivery checks.

## Setup

Requires Terraform >= 1.6 and integrations/github 6.7.5. Version 6.7.5 replaces the worksheet's 6.7.2 because of an internal provider validation error.

Copy the example and replace the placeholders:

```bash
umask 077
cp terraform.tfvars.example terraform.tfvars
```

Set a short-lived GitHub classic personal access token with public_repo and read:org in the current Bash session:

```bash
read -r -s -p 'GitHub token: ' GITHUB_TOKEN
printf '\n'
export GITHUB_TOKEN
terraform init
terraform fmt
terraform validate
terraform plan -out=lab.tfplan
terraform show lab.tfplan
terraform apply lab.tfplan
terraform plan
unset GITHUB_TOKEN
```

Review the saved plan before applying it. For new infrastructure the repository name must be free. Existing infrastructure requires its original Terraform state or explicit imports. Cloning this Git repository does not restore Terraform state.

Keep terraform.tfvars, local state and saved plans protected and out of Git. Do not publish tokens or the real webhook URL.

## Work completed

The existing repository was imported. Branch protection and webhook are managed by Terraform. Drift was detected and restored. Delivery and webhook-disable checks were performed. Collaborator and approval checks were omitted because the work was performed individually.
