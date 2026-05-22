# Terraform ASG ELB

This project is an AWS exercise I did to practice deploying an Auto Scaling Group and a Load Balancer on AWS with Terraform.

The configuration creates:

- a VPC
- two public subnets
- an internet gateway and route table
- a security group for HTTP and SSH
- a launch configuration
- an Auto Scaling Group
- a classic Elastic Load Balancer
- CloudWatch alarms and scaling policies

## What this exercise covers

The goal was to build a simple scalable web setup in `us-east-1` using Terraform.

## Files

- `versions.tf` Terraform and provider requirements
- `main.tf` AWS infrastructure resources
- `.gitignore` local Terraform ignore rules

## Requirements

- Terraform 1.5+
- an AWS account or temporary lab account
- AWS region set to `us-east-1`

## How to run

```powershell
cd terraform-asg-elb
terraform init
terraform apply
```

## Notes

- This repo is based on a hands-on Terraform exercise.
- Terraform state and other generated files are excluded from Git.