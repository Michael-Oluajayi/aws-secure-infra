# AWS Secure Infrastructure

## Overview
This project deploys a secure cloud infrastructure on AWS using Terraform (Infrastructure as Code). The environment is built with security-first principles, ensuring all resources are locked down, encrypted, and follow AWS security best practices.

## Architecture
- **VPC** — Isolated virtual network with custom CIDR block
- **Subnet** — Private subnet in us-east-1a
- **Security Group** — Denies all inbound traffic by default
- **KMS Key** — Customer managed encryption key for data at rest
- **S3 Bucket** — Encrypted storage using KMS, all public access blocked

## Security Features
- All inbound traffic denied by default
- S3 bucket encrypted with AWS KMS (SSE-KMS)
- Public access completely blocked on S3
- Infrastructure deployed as code — no manual console clicks
- Reproducible and version controlled

## Tools Used
- Terraform v1.15.5
- AWS CLI
- AWS Services: VPC, EC2, S3, KMS

## How to Deploy
1. Clone this repository
2. Configure AWS credentials: `aws configure`
3. Initialize Terraform: `terraform init`
4. Preview changes: `terraform plan`
5. Deploy: `terraform apply`

## What I Learned
Building this project taught me how to automate secure cloud infrastructure using Terraform. I learned how KMS encryption works at rest, how to properly lock down S3 buckets to prevent data breaches, and how to design a VPC with security-first network architecture.

## Author
[Michael Olu-Ajayi](https://www.linkedin.com/in/michael-oluajayi/) | Cloud Security | CompTIA Security+
