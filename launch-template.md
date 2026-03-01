# EC2 Launch Template Configuration

## Template: prod-launch-template

The Launch Template is the saved blueprint every auto-scaled
EC2 instance is created from. When the Auto Scaling Group
needs to add a new instance, it follows this template exactly.

## Basic Settings

| Setting | Value |
|---------|-------|
| Template name | prod-launch-template |
| AMI | Amazon Linux 2023 AMI (free tier eligible) |
| Instance type | t2.micro |
| Key pair | prod-key (RSA, .pem format) |
| Security group | web-sg |
| IAM instance profile | prod-ec2-role |

## Storage

| Setting | Value |
|---------|-------|
| Volume type | gp3 (General Purpose SSD) |
| Size | 8 GB |
| Delete on termination | Yes |

## User Data (Startup Script)

This script runs automatically every time a new EC2 instance
is launched from this template. It installs Apache (the web
server) and the stress tool (used to simulate CPU load for
testing the autoscaler).

```bash
#!/bin/bash
yum update -y
yum install -y httpd stress
systemctl enable httpd
systemctl start httpd
```

Without this script, new instances would launch with nothing
running on them and would immediately fail the load balancer
health checks.

## Why t2.micro?

t2.micro is free tier eligible so it does not consume paid
credits. It has enough CPU capacity to demonstrate autoscaling
behaviour when the stress tool is used to simulate load.
