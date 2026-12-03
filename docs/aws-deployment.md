# AWS deployment

DevTrack also runs on AWS, alongside the Render deployment. The same Docker image is built for ARM64 (Graviton) and deployed to ECS Fargate.

**Live on AWS:** https://d3fmip6gdm3y2w.cloudfront.net

## Architecture

```mermaid
flowchart LR
    U[Browser] -->|HTTPS| CF[CloudFront]
    CF -->|HTTP, CloudFront IPs only| ALB[Application Load Balancer]
    ALB -->|:8080, health /api/health| ECS[ECS Fargate Spot task<br/>ARM64, 0.5 vCPU / 1 GB]
    ECS -->|TLS :5432| RDS[(RDS PostgreSQL 17<br/>private, encrypted)]
    ECS -->|logs| CW[CloudWatch Logs]
    SM[Secrets Manager<br/>RDS-managed password] -.->|injected at start| ECS
    GH[GitHub Actions] -->|OIDC role| ECR[ECR]
    GH -->|new task definition| ECS
    ECR -->|image| ECS
```

| Resource | Configuration |
|---|---|
| ECR `devtrack` | Scan on push, lifecycle keeps the last 5 images |
| ECS cluster `devtrack` | Fargate Spot capacity provider, service `devtrack` with deployment circuit breaker and automatic rollback |
| Task definition | [`infra/aws/task-definition.json`](../infra/aws/task-definition.json): ARM64, 0.5 vCPU, 1 GB, `JAVA_TOOL_OPTIONS=-XX:MaxRAMPercentage=75` |
| RDS `devtrack-db` | PostgreSQL 17, db.t4g.micro, 20 GB gp3, single AZ, not publicly accessible, storage encrypted, deletion protection, 1-day backups |
| Secrets | RDS-managed master password in Secrets Manager, injected as `POSTGRES_PASSWORD` by the ECS execution role |
| Network | Default VPC. Security groups chain CloudFront prefix list → ALB (80) → tasks (8080) → RDS (5432) |
| Load balancer | ALB target group on `/api/health` (database-aware readiness) |
| CloudFront | HTTPS for viewers, caching disabled, all viewer headers and cookies forwarded so sessions and CSRF work |
| Logs | CloudWatch log group `/ecs/devtrack`, 14-day retention |
| Region | us-east-2 (Ohio) |

The application needed no code changes. It already reads `DATABASE_URL`, `DATABASE_USER`, `POSTGRES_PASSWORD` and `SESSION_COOKIE_SECURE` from the environment. On AWS the JDBC URL uses `sslmode=require`, because RDS for PostgreSQL 17 requires TLS.

## Deploy flow

[`.github/workflows/deploy-aws.yml`](../.github/workflows/deploy-aws.yml) runs after the CI workflow succeeds on `main`, and can also be started manually:

1. It assumes `devtrack-github-deploy` through GitHub OIDC. The role trusts only `repo:bharath4980/devtrack:ref:refs/heads/main` and can push only to the `devtrack` ECR repository and update only the `devtrack` service.
2. It builds the image natively on an ARM64 runner and pushes it tagged with the short commit SHA.
3. It renders a new task definition revision with that image and deploys it, waiting for the service to become stable.

If a new task fails its health checks, the circuit breaker rolls the service back to the previous revision.

A CodeBuild project, `devtrack-image`, can also build `main` inside AWS and push it to ECR. It was used for the first deployment.

## Operations

```bash
# Follow application logs
aws logs tail /ecs/devtrack --follow --region us-east-2

# Service status and recent events
aws ecs describe-services --cluster devtrack --services devtrack --region us-east-2 \
  --query 'services[0].[runningCount,deployments[0].rolloutState,events[0:3].message]'

# Pause the app (load balancer, CloudFront and RDS keep running)
aws ecs update-service --cluster devtrack --service devtrack --desired-count 0 --region us-east-2
```

## Cost

The account runs on AWS Free plan credits. A budget, `DevTrack-AWS-Credit-Usage`, emails at 50% and 80% of the remaining credits. The main costs are the load balancer and its public IPv4 addresses, the db.t4g.micro instance and the Fargate Spot task. That comes to roughly $45 a month.
