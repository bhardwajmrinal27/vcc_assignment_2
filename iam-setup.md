# IAM Configuration

## Principle: Least Privilege

Every identity — human or service — was given only the
permissions it actually needs. Nothing more. This limits
the damage if any account or instance is ever compromised.

---

## IAM Role: prod-ec2-role (attached to EC2 instances)

EC2 instances use this role instead of the default Compute
service account, which has broader permissions than needed.

| Policy | Why It Is Needed |
|--------|-----------------|
| CloudWatchAgentServerPolicy | Send CPU metrics to CloudWatch — the autoscaler reads these |
| AmazonS3ReadOnlyAccess | Read static files from S3 buckets |
| AmazonSSMManagedInstanceCore | Connect via Session Manager if SSH stops working |

### How to create and attach this role

1. Go to IAM → Roles → Create Role
2. Select AWS Service → EC2
3. Add the three policies listed above
4. Name it prod-ec2-role and click Create Role
5. Go to EC2 → Launch Templates → prod-launch-template
6. Click Actions → Modify Template
7. Under Advanced Details set IAM instance profile to prod-ec2-role
8. Save as a new version and set it as default

---

## IAM Users (Human Access)

| Who | Policy Assigned | What They Can Do |
|-----|----------------|-----------------|
| Project owner | AdministratorAccess | Full control — credentials never shared |
| DevOps engineer | AmazonEC2FullAccess | Manage EC2 only, nothing outside it |
| Team members | AmazonEC2ReadOnlyAccess | View everything, change nothing |

### How to create an IAM user

1. Go to IAM → Users → Create User
2. Enter the username
3. Enable AWS Management Console access
4. On the permissions page select Attach policies directly
5. Search for and add the appropriate policy from the table above
6. Click Next then Create User
7. Share login credentials securely — never via email or chat

---

## Why Not Use the Root Account?

The root account has unrestricted access to everything in AWS.
Using it for day-to-day work means one compromised password
gives an attacker full control over the entire AWS account
including billing, IAM, and all services.

Creating individual IAM users with only the permissions they
need means a compromised account has a limited blast radius —
it cannot escalate permissions or access services outside
its assigned scope.
