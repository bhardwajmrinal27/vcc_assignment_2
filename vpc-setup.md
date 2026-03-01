# VPC and Network Configuration

## VPC Details

| Setting | Value |
|---------|-------|
| VPC Name | prod-vpc |
| IPv4 CIDR | 10.10.0.0/16 |
| Region | us-east-1 (N. Virginia) |
| Tenancy | Default |

## Subnets

Two subnets were created in different availability zones.
The Application Load Balancer requires subnets in at least
two availability zones — that is why two are needed.

| Setting | Subnet 1 | Subnet 2 |
|---------|----------|----------|
| Name | prod-subnet-1 | prod-subnet-2 |
| Availability Zone | us-east-1a | us-east-1b |
| IPv4 CIDR | 10.10.1.0/24 | 10.10.2.0/24 |

## Internet Gateway

| Setting | Value |
|---------|-------|
| Name | prod-igw |
| Attached to | prod-vpc |

## Route Table

A route was added to the VPC's main route table to direct
all external traffic through the Internet Gateway.

| Destination | Target |
|-------------|--------|
| 0.0.0.0/0 | prod-igw |

## Why a Custom VPC?

The default VPC that AWS creates has settings that are too
open for a production-style setup. Creating a custom VPC
gives full control over subnets, routing, and security rules
from the start rather than inheriting defaults that were
designed for convenience, not security.
