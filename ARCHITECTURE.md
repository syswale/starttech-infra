# StartTech Cloud Architecture

Everything runs in `us-east-1`. The design keeps the static frontend apart from the backend compute that scales, and uses managed AWS services where they save operational work. This document describes **what the Terraform in this repo builds today**. Planned improvements are marked as such.

## 1. Networking (`modules/networking`)

- **VPC** `10.0.0.0/16` with DNS hostnames enabled.
- **Two public subnets**, `10.0.1.0/24` in `us-east-1a` and `10.0.2.0/24` in `us-east-1b`. The ALB needs two AZs, and having two lets the ASG survive the loss of one AZ.
- **Internet Gateway** and one public route table (`0.0.0.0/0` goes to the IGW), associated with both subnets.
- **No private subnets or NAT Gateway yet.** That's a cost decision. Instances get public IPs, and only the security groups below control who can reach them.

## 2. Security groups (chained)

| Group | Inbound | From |
|---|---|---|
| ALB SG | 80, 443 | `0.0.0.0/0` |
| EC2 SG | 8080 | **ALB SG only** |
| Redis SG | 6379 | **EC2 SG only** |

Each tier only accepts traffic from the security group in front of it, never from a CIDR. Allowing the ALB SG on port 8080 is also what lets the target-group health checks reach the instances.

## 3. Compute (`modules/compute`)

- **Application Load Balancer** listening on HTTP :80. It forwards to a target group on :8080 with a health check on `GET /health` (expects 200, healthy after 2 checks, unhealthy after 5).
- **Launch template:** Amazon Linux 2023, `t3.micro`, instance profile, and `user_data.sh`.
- **Auto Scaling Group:** min 1, desired 1, max 3, across both subnets, with `health_check_type = "ELB"`, so an instance that fails the ALB health check gets replaced.
- **Instance bootstrap (`user_data.sh`):** installs Docker and the CloudWatch agent, logs in to ECR, reads the MongoDB URI from SSM Parameter Store with decryption, runs the API container with `--restart unless-stopped`, and ships the container logs to CloudWatch Logs.
- **IAM role:** `AmazonEC2ContainerRegistryReadOnly`, `CloudWatchAgentServerPolicy`, and an inline policy allowing `ssm:GetParameter` on `/starttech/prod/mongodb_uri` (plus `kms:Decrypt`). No credentials are stored on the instance.

## 4. Frontend delivery and cache (`modules/storage`)

- **S3 bucket** with a random name suffix and static website hosting. `index.html` is also the error document, so client-side routes work.
- **CloudFront** uses the S3 website endpoint as its origin, redirects viewers to HTTPS, and uses the default CloudFront certificate.
- **ElastiCache Redis 7** (`cache.t3.micro`, one node) for API caching, reachable only from the EC2 SG.

The bucket currently allows public reads, because that's what S3 website hosting needs. *Planned:* switch to a private bucket with CloudFront Origin Access Control.

## 5. Data

MongoDB runs outside AWS on **MongoDB Atlas**. Its connection string is a `SecureString` in SSM, so it never appears in Terraform state, user data or Git.

## 6. Observability

- Container logs go to the CloudWatch log group `/ecs/<project>-backend`, with one stream per instance.
- `monitoring/` contains a dashboard definition, a CPU alarm and saved Logs Insights queries.

## 7. Deployment flow

1. **Infrastructure:** a push to `terraform/**` on `main` runs fmt, validate, plan and apply (this repo).
2. **Backend:** a push to `backend/**` runs the Go tests, builds the image, runs a Trivy scan, pushes to ECR and starts an ASG **instance refresh** (rolling, with at least 50% of instances healthy). See [starttech-application](https://github.com/syswale/starttech-application).
3. **Frontend:** a push to `frontend/**` runs the Vite build, `aws s3 sync --delete` and a CloudFront invalidation.
