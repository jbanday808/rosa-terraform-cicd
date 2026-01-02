# rosa-terraform-cicd

A ROSA (Red Hat OpenShift Service on AWS) CI/CD pipeline that clones this GitHub repo and runs Terraform (init/plan/apply) to automate secure AWS deployments in us-east-1.

---

## 1) What This Project Does

This project demonstrates how to:
- Build a ROSA pipeline using OpenShift Pipelines (Tekton) Pipeline Builder
- Run Terraform with a remote backend (S3) and state locking (DynamoDB)
- Store AWS credentials securely in OpenShift using a Secret + ServiceAccount
- Deploy AWS infrastructure (starter VPC) using a repeatable pipeline

---

## 2) Architecture (High Level)

### Pipeline Flow
1) Clone repo from GitHub (git-clone)  
2) Terraform init (connect backend + download providers)  
3) Terraform plan (preview changes)  
4) Terraform apply (deploy changes when approved)

### Security Model
- AWS credentials are stored as an OpenShift Secret (`aws-creds`)
- The pipeline runs as a ServiceAccount (`pipeline-sa`)
- Terraform state is stored in S3 and locked using DynamoDB

---

## 3) Repo Structure

```text
rosa-terraform-cicd/
  terraform/
    backend.tf          # S3 remote state + DynamoDB lock
    provider.tf         # AWS provider config
    vpc.tf              # VPC + subnet resources
    variables.tf        # Terraform variables
    outputs.tf          # Terraform outputs
    terraform.tfvars    # Environment values
