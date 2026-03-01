# Auto Scaling Configuration

## Auto Scaling Group: prod-asg

| Setting | Value |
|---------|-------|
| Group name | prod-asg |
| Launch template | prod-launch-template |
| VPC | prod-vpc |
| Subnets | prod-subnet-1 (us-east-1a), prod-subnet-2 (us-east-1b) |
| Load balancer | prod-alb |
| Target group | prod-target-group |
| ELB health checks | Enabled |
| Health check grace period | 120 seconds |
| Desired capacity | 2 |
| Minimum capacity | 2 |
| Maximum capacity | 10 |

## Scaling Policy

| Setting | Value |
|---------|-------|
| Policy type | Target tracking scaling |
| Policy name | cpu-target-tracking |
| Metric | Average CPU utilization |
| Target value | 60% |
| Instance warmup | 60 seconds |

## Load Balancer: prod-alb

| Setting | Value |
|---------|-------|
| Type | Application Load Balancer |
| Scheme | Internet-facing |
| VPC | prod-vpc |
| Availability Zones | us-east-1a, us-east-1b |
| Security group | alb-sg |

## Target Group: prod-target-group

| Setting | Value |
|---------|-------|
| Target type | Instances |
| Protocol | HTTP |
| Port | 80 |
| Health check path | / |
| Healthy threshold | 2 consecutive successes |
| Unhealthy threshold | 3 consecutive failures |
| Check interval | 30 seconds |
| Timeout | 10 seconds |

## Why These Values?

| Setting | Reason |
|---------|--------|
| Target CPU 60% | Leaves buffer before performance degrades |
| Minimum 2 instances | One can fail while the other keeps serving traffic |
| Maximum 10 instances | Caps cost during unexpected spikes |
| Warmup 60s | New instances not counted before startup completes |
| Grace period 120s | Apache needs time to install before health checks begin |

## How Scaling Works Step by Step

1. CloudWatch collects average CPU from all running instances every 60 seconds
2. When average CPU exceeds 60%, the cpu-target-tracking policy triggers
3. The ASG launches a new instance using prod-launch-template
4. The startup script installs and starts Apache automatically
5. The 120 second grace period runs before health checks begin
6. Once the instance passes 2 consecutive health checks it is marked healthy
7. The load balancer starts routing traffic to the new instance
8. When CPU drops back down, instances are removed one by one until minimum 2 is reached
