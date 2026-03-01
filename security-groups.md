# Security Group Configuration

Two security groups were created — one for the load balancer
and one for the EC2 instances. Keeping them separate is what
allows the EC2 security group to reference the load balancer
security group as its traffic source.

---

## Security Group 1: alb-sg (Load Balancer)

| Setting | Value |
|---------|-------|
| Name | alb-sg |
| VPC | prod-vpc |
| Description | Security group for the Application Load Balancer |

### Inbound Rules

| Type | Protocol | Port | Source |
|------|----------|------|--------|
| HTTP | TCP | 80 | 0.0.0.0/0 (anywhere) |
| HTTPS | TCP | 443 | 0.0.0.0/0 (anywhere) |

### Outbound Rules
All traffic allowed (default).

---

## Security Group 2: web-sg (EC2 Instances)

| Setting | Value |
|---------|-------|
| Name | web-sg |
| VPC | prod-vpc |
| Description | Security group for EC2 instances in the Auto Scaling Group |

### Inbound Rules

| Type | Protocol | Port | Source | Why |
|------|----------|------|--------|-----|
| HTTP | TCP | 80 | alb-sg | Only load balancer can send web traffic to instances |
| SSH | TCP | 22 | My IP (/32) | Only trusted IP can access via SSH |

### Outbound Rules
All traffic allowed (default).

---

## The Key Security Decision

The HTTP source for web-sg is set to **alb-sg** — not 0.0.0.0/0.
This means EC2 instances only accept web traffic that came
through the load balancer. Anyone trying to connect directly
to an EC2 instance IP address gets silently blocked.
This is the most important security configuration in the setup.

## How Priority Works

Unlike GCP which uses numbered priority rules, AWS Security Groups
are additive — if a rule allows something, it is allowed. Traffic
is only blocked if no rule matches it. The separation of alb-sg
and web-sg creates a layered boundary where instances are never
directly reachable from the internet.
