# AWS Virtual Machine Setup with Auto-Scaling and Security

This repository documents the complete configuration used to set up
a Virtual Machine on Amazon Web Services (AWS) with auto-scaling
policies and security controls.

Everything was configured through the AWS Management Console in a
browser — no command-line tools or scripts were used.

## Project Overview

The goal was to build a cloud environment that:
- Scales up automatically when CPU load goes above 60%
- Scales back down when traffic drops
- Restricts network access using Security Groups
- Controls human and service access using IAM roles and policies

## Repository Structure

| File | What it contains |
|------|-----------------|
| README.md | Project overview (this file) |
| vpc-setup.md | VPC, subnets, IGW and route table settings |
| launch-template.md | EC2 launch template full configuration |
| autoscaling-config.md | ASG settings and scaling policy values |
| security-groups.md | Both security groups with all inbound rules |
| iam-setup.md | IAM role and user policy assignments |
| architecture.svg | Full architecture diagram |

## AWS Resources Created

- **VPC:** prod-vpc (10.10.0.0/16, region: us-east-1)
- **Subnets:** prod-subnet-1 (us-east-1a), prod-subnet-2 (us-east-1b)
- **Internet Gateway:** prod-igw (attached to prod-vpc)
- **Launch Template:** prod-launch-template (t2.micro, Amazon Linux 2023)
- **Auto Scaling Group:** prod-asg (min 2, max 10, target CPU 60%)
- **Load Balancer:** prod-alb (Application Load Balancer, internet-facing)
- **Target Group:** prod-target-group (HTTP port 80, health check every 30s)
- **Security Groups:** alb-sg (for load balancer), web-sg (for EC2 instances)
- **IAM Role:** prod-ec2-role (least privilege — 3 policies only)

## Submitted By

- **Name:** Mrinal Bhardwaj
- **Roll Number:** M25AI2172

## How to Navigate This Repo

Start with `vpc-setup.md` to understand the network foundation,
then `launch-template.md` for the VM configuration, then
`autoscaling-config.md` for the scaling logic, and finally
`security-groups.md` and `iam-setup.md` for the security setup.
