# StartTech Infrastructure (Terraform)

Terraform modules for the AWS infrastructure behind **StartTech**, a full-stack to-do app. The React frontend is served from S3 through CloudFront. The Go API runs in Docker on an Auto Scaling Group behind an Application Load Balancer, with ElastiCache Redis as a cache and MongoDB Atlas as the database.

The application code and its CI/CD pipelines are in [starttech-application](https://github.com/syswale/starttech-application).

## Architecture

```mermaid
flowchart LR
    user([User browser])

    user -->|HTTPS| cf[CloudFront]
    cf -->|HTTP origin| s3[(S3 static website<br/>React build)]

    user -->|HTTP :80| alb[Application Load Balancer]

    subgraph vpc["VPC 10.0.0.0/16 (us-east-1)"]
        subgraph pub["Public subnets us-east-1a / 1b"]
            alb
            subgraph asg["Auto Scaling Group (1 to 3 x t3.micro, AL2023)"]
                ec2a[EC2: Docker<br/>Go API :8080]
                ec2b[EC2: Docker<br/>Go API :8080]
            end
            redis[(ElastiCache Redis 7)]
        end
    end

    alb -->|/health check, :8080| asg
    asg --> redis
    asg -->|pull image| ecr[(Amazon ECR)]
    asg -->|read Mongo URI| ssm[SSM Parameter Store]
    asg -->|container logs| cw[CloudWatch Logs]
    asg --> atlas[(MongoDB Atlas)]
```

More detail on each layer is in [ARCHITECTURE.md](ARCHITECTURE.md), and day-2 operations are in [RUNBOOK.md](RUNBOOK.md).

## Modules

| Module | What it creates |
|---|---|
| `modules/networking` | VPC, two public subnets, Internet Gateway, route table, and the ALB, EC2 and Redis security groups (each one only allows traffic from the tier in front of it) |
| `modules/compute` | IAM role and instance profile (ECR read, CloudWatch agent, one SSM parameter), ALB, target group with a `/health` check, launch template, ASG |
| `modules/storage` | S3 website bucket for the frontend, CloudFront distribution (HTTPS redirect), ElastiCache Redis cluster |

`modules/compute/user_data.sh` bootstraps each instance on first boot. It installs Docker and the CloudWatch agent, logs in to ECR, reads the MongoDB URI from SSM, starts the container and ships its logs to CloudWatch.

## Deploy

**Prerequisites:** Terraform 1.5 or later, AWS CLI v2, a backend image already pushed to ECR, and the MongoDB connection string stored in SSM:

```bash
aws ssm put-parameter --name /starttech/prod/mongodb_uri \
  --type SecureString --value '<your Atlas connection string>'
```

Then:

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars   # set ecr_image_uri and jwt_secret
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
terraform output   # load_balancer_dns, cloudfront_url, s3_bucket_name
```

`scripts/deploy-infrastructure.sh` runs the same steps.

## CI/CD

`.github/workflows/infrastructure-deploy.yml` runs on every push to `main` that touches `terraform/**`, and can also be started by hand. It runs `fmt -check`, `validate`, `plan -out=tfplan`, then `apply tfplan`. The image URI and JWT secret come from GitHub Secrets as `TF_VAR_` environment variables, so they never appear in the code.

## Monitoring

`monitoring/` holds a CloudWatch dashboard definition, a CPU alarm (above 80% for 5 minutes) and Logs Insights queries for recent errors and log volume.

## Known limitations and next steps

These are deliberate cost trade-offs for a demo, or gaps I'd close next:

- **No remote state backend.** CI starts from an empty state on every run. Next step: an S3 backend with DynamoDB locking, which I built in [advanced-terraform](https://github.com/syswale/advanced-terraform).
- **Everything is in public subnets** (EC2 and Redis included) to avoid NAT Gateway costs. Security groups limit access, but for production I'd put EC2 and Redis in private subnets with a NAT Gateway.
- **The S3 bucket is public** (static website hosting). CloudFront Origin Access Control on a private REST endpoint would make CloudFront the only way in.
- **HTTP only on the ALB.** Next step: an ACM certificate with an HTTPS listener and an HTTP-to-HTTPS redirect.
- **The JWT secret is passed in through user data.** Moving it to SSM, like the Mongo URI, would keep it out of the launch template.
- **The ASG size is hard-coded** (min 1, max 3) in `modules/compute/main.tf`.

## Tear down

```bash
cd terraform
terraform destroy
```

The bucket has `force_destroy = true`, so `destroy` empties it first. After destroy, delete the SSM parameter and the ECR images, since Terraform doesn't manage them.

## Repository layout

```text
terraform/
  main.tf, variables.tf, outputs.tf, terraform.tfvars.example
  modules/networking/   VPC, subnets, routing, security groups
  modules/compute/      IAM, ALB, launch template, ASG, user_data.sh
  modules/storage/      S3, CloudFront, ElastiCache
scripts/deploy-infrastructure.sh
monitoring/             dashboard, alarm, Logs Insights queries
.github/workflows/infrastructure-deploy.yml
```
