# StartTech Infrastructure Runbook

## 1. Changing infrastructure

Make every change through Terraform. A change made in the console causes **state drift**, and the next `apply` will undo it.

**Detect and fix drift:**

```bash
cd terraform
terraform plan -refresh-only   # shows what changed outside Terraform
terraform plan                 # shows what apply would do to bring it back
terraform apply
```

If a console change was intended, copy it into the code first, then run `plan` and confirm it shows no changes.

## 2. Scaling the backend

The ASG size is set in `terraform/modules/compute/main.tf`:

```hcl
min_size         = 1
max_size         = 3
desired_capacity = 1
```

Change the values, then run `terraform plan` and `terraform apply`. For a short-term spike, an operator can raise the desired capacity without a code change:

```bash
aws autoscaling set-desired-capacity --auto-scaling-group-name starttech-prod-asg --desired-capacity 2
```

The next `terraform apply` sets it back to the value in the code.

## 3. Backend is unhealthy (ALB returns 502 or 503)

1. **Check the targets:**
   ```bash
   aws elbv2 describe-target-health --target-group-arn <tg-arn>
   ```
   `unhealthy` with `Health checks failed` means the app isn't answering `/health` on :8080.
2. **Check the container logs** in the CloudWatch log group `/ecs/starttech-prod-backend`. A failing Mongo connection usually means a wrong or missing SSM parameter.
3. **Check the bootstrap.** Use Session Manager or SSH, then:
   ```bash
   sudo cat /var/log/cloud-init-output.log   # did user_data finish?
   sudo docker ps -a                         # is the container running or restarting?
   sudo docker logs starttech-backend --tail 50
   ```
4. **A bad deploy:** cancel the rolling update with `scripts/rollback.sh` in the application repo. Then push a fixed image, or retag the last good image (each image is also tagged with its commit SHA) as `latest` and start a new instance refresh.

## 4. Frontend shows an old version

```bash
aws cloudfront create-invalidation --distribution-id <id> --paths "/*"
```

## 5. Tear down (to avoid costs)

```bash
cd terraform && terraform destroy
aws ssm delete-parameter --name /starttech/prod/mongodb_uri
aws ecr batch-delete-image --repository-name starttech-backend --image-ids imageTag=latest
```

The ALB and ElastiCache cost money every hour, even when idle.
