# elevate_labs-day-3

terraform init | tee -a execution_logs.txt
terraform plan | tee -a execution_logs.txt
terraform apply -auto-approve | tee -a execution_logs.txt

terraform destroy -auto-approve | tee -a execution_logs.txt






# Task 3: Docker Provisioning with Terraform

## Objective
Provision a local Docker container using Infrastructure as Code (IaC) with Terraform.

## Tools Used
- Terraform
- Docker

## Steps
1. Defined provider and resource blocks in `main.tf`.
2. Ran `terraform init`, `plan`, and `apply` to provision a container.
3. Verified the container using `docker ps`.
4. Destroyed it using `terraform destroy`.

## Output
A local NGINX container running on port 8080.

## Interview Questions Prepared
See below:
- What is IaC?
- How does Terraform work?
- What is Terraform state file?
- Difference between `apply` and `plan`?
- What are Terraform providers?
- What is resource dependency?
- How do you handle secret variables?
- Benefits of Terraform
