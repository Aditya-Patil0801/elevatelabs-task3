##Elevate Labs DevOps Task 3: Infrastructure as Code (IaC) with Terraform

Provisioning and destroying a local Docker container using **Terraform** and the **Docker provider** on Debian.

## Overview
This project uses declarative Infrastructure as Code (`main.tf`) to pull an `nginx:alpine` image and run a local container mapped to port `8085` (after resolving port conflicts on `8081` and `8082`), inspect Terraform state, and tear down the resources cleanly with `terraform destroy`.

## Repository Structure
- `main.tf` — Terraform configuration defining the `kreuzwerker/docker` provider, `docker_image.nginx`, and `docker_container.terraform_nginx` resources
- `.gitignore` — Ignores `.terraform/`, `*.tfstate`, `*.tfstate.*`, `.terraform.lock.hcl`, logs, and editor swap files
- `logs/` — Saved execution logs from Terraform commands (`init`, `plan`, `apply`, `state`, and `destroy`)
- `README.md` — Project documentation

## Workflow Executed
1. **Initialize & Preview:**
   '''bash
    terraform init
    terraform plan

2. **Provision Container:**
   '''bash
    terraform apply

3. **Inspect State:**
   '''bash
    terraform state list
    terraform state show docker_container.terraform_nginx

4. **Destroy Infrastructure:**
   '''bash
    terraform destroy


## Key Takeaways

    Declarative IaC: Infrastructure is defined in main.tf rather than created with manual docker run commands.

    Plan vs. Apply: terraform plan previews changes before terraform apply provisions or updates resources.

    State & Teardown: Terraform tracks managed resources in state and removes them cleanly on terraform destroy without leaving untracked .terraform/ or state files in Git.
