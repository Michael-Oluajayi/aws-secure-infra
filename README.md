# AWS Secure Infrastructure

![Checkov](https://github.com/Michael-Oluajayi/aws-secure-infra/actions/workflows/checkov.yml/badge.svg)

## Overview
This project deploys a secure cloud infrastructure on AWS using Terraform (Infrastructure as Code). The environment is built with security-first principles, ensuring all resources are locked down, encrypted, logged, and follow AWS security best practices.

## Architecture
- **VPC**: Isolated virtual network with custom CIDR block and flow logs enabled
- **Subnet**: Private subnet in us-east-1a that never assigns public IPs
- **Security Groups**: Default VPC security group locked down; custom group denies all inbound and only allows outbound HTTPS
- **KMS Key**: Customer managed key with automatic rotation and an explicit key policy
- **S3 Data Bucket**: KMS-encrypted, versioned, public access blocked, lifecycle rules, access logging on
- **S3 Log Bucket**: Receives S3 access logs and VPC flow logs, enforces TLS, expires logs after 365 days

## Security Features
- All inbound traffic denied by default, outbound limited to HTTPS
- VPC flow logs capture every accepted and rejected connection
- S3 data encrypted with AWS KMS (SSE-KMS) and the key rotates automatically
- Versioning protects against accidental deletes and ransomware-style overwrites
- Every request to the data bucket is logged
- Public access completely blocked on both buckets
- Infrastructure deployed as code, no manual console clicks

## Security Scanning (DevSecOps)
Every push and pull request runs [Checkov](https://www.checkov.io/) in GitHub Actions to scan the Terraform for misconfigurations before anything gets deployed.

| Scan | Passed | Failed | Skipped |
|---|---|---|---|
| First scan | 18 | 12 | 0 |
| After fixes | 41 | 0 | 7 |

The 7 skipped checks are documented inline in `main.tf` with a reason for each, for example cross-region replication being out of scope for a single-region lab, and the log bucket using SSE-S3 because S3 access logging cannot deliver to SSE-KMS buckets.

## Tools Used
- Terraform
- Checkov and GitHub Actions
- AWS CLI
- AWS Services: VPC, EC2, S3, KMS, VPC Flow Logs

## How to Deploy
1. Clone this repository
2. Configure AWS credentials: `aws configure`
3. Initialize Terraform: `terraform init`
4. Preview changes: `terraform plan`
5. Deploy: `terraform apply`

## Teardown
Run `terraform destroy` when you're done so nothing keeps running. Both buckets have versioning on, so empty them first (including old versions) or the destroy will fail on non-empty buckets.

## What I Learned
Building this project taught me how to automate secure cloud infrastructure using Terraform. I learned how KMS encryption works at rest, how to properly lock down S3 buckets to prevent data breaches, and how to design a VPC with security-first network architecture. Adding Checkov showed me how to catch misconfigurations automatically, fix them, and document the risk decisions behind the ones I chose to skip.

## Author
[Michael Olu-Ajayi](https://www.linkedin.com/in/michael-oluajayi/) | Cloud Security | CompTIA Security+
