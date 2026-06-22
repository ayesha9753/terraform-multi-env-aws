# Multi-Environment AWS Infrastructure with Terraform Modules

Reusable Terraform modules provisioning dev, staging, and production environments on AWS. Automated plan and apply through GitHub Actions with manual approval gates for production.

![Architecture](architecture.png)

## Overview

The client was managing three AWS environments through the console. Dev, staging, and production had drifted apart over time — different VPC configurations, inconsistent security groups, and no version control on infrastructure changes. A change in production required manually replicating steps across environments, which led to configuration drift and occasional outages.

This project replaced all of that with a modular Terraform setup where every environment is provisioned from the same codebase, differing only in variables (instance sizes, replica counts, WAF rules). Changes go through a CI pipeline with automated validation and security scanning before they touch any environment.

## What Was Built

**Terraform Modules**
- `modules/vpc` — VPC, public/private subnets, NAT Gateway, Internet Gateway, route tables, flow logs
- `modules/eks` — EKS cluster, managed node groups, IRSA, Cluster Autoscaler, CoreDNS, EBS CSI driver
- `modules/rds` — RDS PostgreSQL, Multi-AZ failover, automated backups, parameter groups
- `modules/elasticache` — ElastiCache Redis, cluster mode, replication, encryption at rest and in transit
- `modules/storage` — S3 buckets, lifecycle policies, CloudFront CDN, Origin Access Identity
- `modules/security` — IAM roles, security groups, KMS keys, WAF rules, AWS Config, GuardDuty

**Environment Separation**
- Terraform workspaces with environment-specific variable files (`dev.tfvars`, `staging.tfvars`, `prod.tfvars`)
- Each environment gets its own VPC CIDR range, instance sizes, replica counts, and security posture
- Dev runs minimal resources for cost efficiency, production runs Multi-AZ with read replicas and full WAF

**CI/CD Pipeline (GitHub Actions)**
- `terraform fmt` — format validation
- `terraform validate` — syntax check
- Checkov — security policy scan
- `terraform plan` — preview all changes
- Manual approval gate (production only)
- `terraform apply` — deploy infrastructure

**State Management**
- Remote state stored in S3 with versioning and AES-256 encryption
- DynamoDB table for state locking to prevent concurrent modifications
- Separate state files per environment

## Environment Comparison

| Resource | Dev | Staging | Production |
|---|---|---|---|
| EKS Nodes | 2 (t3.medium) | 3 (t3.large) | 5-10 (m5.xlarge) |
| RDS | Single-AZ, 20GB | Multi-AZ, 50GB | Multi-AZ + Read Replica, 200GB |
| Redis | 1 node | 2 nodes, replication | 3 shards, 2 replicas, encryption |
| WAF | None | Basic rules | Full ruleset + geo-restriction |
| Deploy Gate | Auto on merge | Auto on merge | Manual approval required |
| Est. Cost | ~$180/mo | ~$450/mo | ~$1,800/mo |

## Tech Stack

```
IaC                Terraform · Modules · Workspaces · Remote State · Variables
Compute            EKS · EC2 · Fargate profiles
Database           RDS PostgreSQL · ElastiCache Redis
Networking         VPC · Subnets · NAT · ALB · Route 53 · CloudFront
Security           IAM · KMS · WAF · GuardDuty · Checkov · AWS Config
CI/CD              GitHub Actions · Manual approval gates
State              S3 · DynamoDB locking · AES-256 encryption
```

## Results

- Provisioning a new environment takes under 5 minutes instead of hours
- All three environments are guaranteed consistent — same modules, different variables
- Security baselines are enforced automatically — pipeline fails on high-severity Checkov findings
- No manual console access needed for any infrastructure change

---

> Infrastructure and pipeline configurations are proprietary and not included in this repository.
