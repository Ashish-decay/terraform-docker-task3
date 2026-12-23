# Task 3: Infrastructure as Code (IaC) with Terraform

## Objective
Provision a local Docker container using Terraform.

## Tools
Terraform, Docker Desktop, Git Bash

## Files
- `main.tf`: Terraform configuration for an Nginx container on port 8081
- `logs.txt`: execution logs
- `screenshots/`: proof of the running container

## Commands Used
| Command | Purpose |
|---|---|
| `terraform init` | Download the Docker provider |
| `terraform plan` | Preview the changes |
| `terraform apply` | Create the image and container |
| `terraform state list` | List managed resources |
| `terraform destroy` | Remove the resources |

## What I Learned
How to create and remove infrastructure using code.

## Screenshots
![Nginx page](screenshots/nginx.png)

![docker ps](screenshots/docker-ps.png)
