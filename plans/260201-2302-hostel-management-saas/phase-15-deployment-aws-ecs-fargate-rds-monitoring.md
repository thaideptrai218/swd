---
phase: 15
title: "Deployment - AWS ECS Fargate, RDS, Monitoring"
status: pending
priority: P1
effort: 20h
dependencies: [14]
blocks: []
---

# Phase 15: Deployment - AWS ECS Fargate, RDS, Monitoring

## Context Links

- [Tech Stack](../../docs/tech-stack.md) - AWS services, monitoring stack
- [Multi-tenant Architecture](../reports/researcher-260201-2254-multitenant-architecture.md) - Scalability, cost management
- [Phase 01](phase-01-project-setup-repo-tooling-docker-cicd.md) - Docker, CI/CD

## Overview

**Priority:** P1 - Critical Path
**Status:** Pending
**Description:** Deploy the platform to AWS production environment: ECS Fargate for compute, RDS PostgreSQL Multi-AZ for database, ElastiCache Redis, S3 + CloudFront for static assets, SQS for queues, Lambda for background jobs. Monitoring via Datadog + Sentry. Auto-scaling for seasonal booking spikes.

## Key Insights

- ECS Fargate eliminates server management; scales containers automatically
- RDS Multi-AZ provides 99.95% uptime SLA for booking-critical operations
- Auto-scaling: target tracking on CPU/memory; scale 2-10 tasks based on load
- Blue-green deployment via ECS for zero-downtime releases
- Seasonal scaling: pre-warm capacity before Vietnamese holiday periods (Tet, etc.)
- Infrastructure as Code via Terraform for reproducibility

## Requirements

### Functional
- Production deployment: API + Web on ECS Fargate behind ALB
- Database: RDS PostgreSQL 16 Multi-AZ with automated backups
- Cache: ElastiCache Redis cluster
- CDN: CloudFront for frontend assets + hostel images
- Queue: SQS for async notifications, reports
- Background: Lambda for image resize, scheduled jobs
- Monitoring: Datadog APM + logs, Sentry error tracking
- DNS: Route 53 for domain management + tenant subdomains

### Non-Functional
- 99.9% uptime SLA
- API response p95 < 500ms
- Auto-scale: 2-10 ECS tasks based on CPU (target 60%)
- RTO: 1 hour; RPO: 5 minutes (via automated backups)
- Zero-downtime deployments
- Monthly infrastructure cost < $600 (MVP)

## Architecture

### AWS Infrastructure

```
                    Route 53 (DNS)
                         │
                    CloudFront (CDN)
                    ┌────┴────┐
                    │         │
              S3 (static)  ALB (Application Load Balancer)
                           ┌──┴──┐
                     ECS Fargate Cluster
                     ├── API Service (2-10 tasks)
                     └── Web Service (2-10 tasks)
                           │
              ┌────────────┼────────────┐
              │            │            │
        RDS PostgreSQL  ElastiCache  SQS Queue
        (Multi-AZ)     (Redis)       │
              │                    Lambda
              │                 (workers)
        S3 (backups)
```

### Environment Strategy

| Environment | Purpose | Infrastructure |
|-------------|---------|---------------|
| Development | Local dev | Docker Compose |
| Staging | Pre-production testing | Reduced AWS (single-AZ, smaller instances) |
| Production | Live traffic | Full AWS (Multi-AZ, auto-scaling) |

### Terraform Module Structure

```
infra/
├── modules/
│   ├── networking/      # VPC, subnets, security groups
│   ├── ecs/             # ECS cluster, services, task definitions
│   ├── rds/             # PostgreSQL RDS instance
│   ├── elasticache/     # Redis cluster
│   ├── s3-cdn/          # S3 buckets + CloudFront
│   ├── sqs-lambda/      # SQS queues + Lambda functions
│   └── monitoring/      # Datadog, CloudWatch alarms
├── environments/
│   ├── staging/
│   │   └── main.tf
│   └── production/
│       └── main.tf
├── variables.tf
└── outputs.tf
```

## Related Code Files

### Create
- `infra/modules/networking/main.tf` - VPC, subnets, security groups
- `infra/modules/ecs/main.tf` - ECS cluster, services, auto-scaling
- `infra/modules/rds/main.tf` - RDS PostgreSQL Multi-AZ
- `infra/modules/elasticache/main.tf` - Redis
- `infra/modules/s3-cdn/main.tf` - S3 + CloudFront
- `infra/modules/sqs-lambda/main.tf` - SQS + Lambda
- `infra/modules/monitoring/main.tf` - CloudWatch alarms, Datadog
- `infra/environments/staging/main.tf`
- `infra/environments/production/main.tf`
- `.github/workflows/deploy.yml` - Deployment workflow
- `scripts/db-migrate-production.sh` - Safe production migration script
- `scripts/health-check.sh` - Post-deploy health verification

### Modify
- `.github/workflows/ci.yml` - Add deploy stage after tests pass
- `docker/api.Dockerfile` - Production optimizations
- `docker/web.Dockerfile` - Production optimizations

## Implementation Steps

1. **Setup AWS infrastructure with Terraform**
   ```hcl
   # VPC with public + private subnets
   module "networking" {
     source = "./modules/networking"
     vpc_cidr = "10.0.0.0/16"
     azs = ["ap-southeast-1a", "ap-southeast-1b"] # Vietnam region
   }

   # ECS Fargate cluster
   module "ecs" {
     source = "./modules/ecs"
     vpc_id = module.networking.vpc_id
     private_subnets = module.networking.private_subnet_ids
     api_image = var.api_image
     web_image = var.web_image
     desired_count = 2
     max_count = 10
     cpu = 512
     memory = 1024
   }
   ```

2. **Configure RDS PostgreSQL**
   ```hcl
   resource "aws_db_instance" "main" {
     engine = "postgres"
     engine_version = "16.4"
     instance_class = "db.t3.medium"
     allocated_storage = 50
     multi_az = true
     backup_retention_period = 7
     backup_window = "03:00-04:00"
     maintenance_window = "sun:04:00-sun:05:00"
     db_name = "swd"
     vpc_security_group_ids = [module.networking.db_sg_id]
     db_subnet_group_name = module.networking.db_subnet_group
   }
   ```

3. **Configure auto-scaling**
   ```hcl
   resource "aws_appautoscaling_target" "api" {
     service_namespace = "ecs"
     resource_id = "service/${aws_ecs_cluster.main.name}/${aws_ecs_service.api.name}"
     scalable_dimension = "ecs:service:DesiredCount"
     min_capacity = 2
     max_capacity = 10
   }

   resource "aws_appautoscaling_policy" "api_cpu" {
     name = "api-cpu-scaling"
     policy_type = "TargetTrackingScaling"
     resource_id = aws_appautoscaling_target.api.resource_id
     target_tracking_scaling_policy_configuration {
       target_value = 60.0
       predefined_metric_specification {
         predefined_metric_type = "ECSServiceAverageCPUUtilization"
       }
     }
   }
   ```

4. **Configure GitHub Actions deploy workflow**
   ```yaml
   # deploy.yml
   name: Deploy
   on:
     push:
       branches: [main]
   jobs:
     deploy:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - name: Configure AWS
           uses: aws-actions/configure-aws-credentials@v4
         - name: Login to ECR
           uses: aws-actions/amazon-ecr-login@v2
         - name: Build + Push API
           run: docker build -f docker/api.Dockerfile -t $ECR_REPO/api:$SHA .
         - name: Build + Push Web
           run: docker build -f docker/web.Dockerfile -t $ECR_REPO/web:$SHA .
         - name: Run migrations
           run: ./scripts/db-migrate-production.sh
         - name: Deploy API (blue-green)
           run: aws ecs update-service --service api --task-definition api:$NEW_REVISION --force-new-deployment
         - name: Deploy Web
           run: aws ecs update-service --service web --task-definition web:$NEW_REVISION --force-new-deployment
         - name: Health check
           run: ./scripts/health-check.sh
   ```

5. **Setup monitoring**
   - Datadog agent as ECS sidecar container
   - Structured JSON logging from NestJS (correlation IDs, tenant context)
   - CloudWatch alarms: CPU > 80%, memory > 80%, 5xx error rate > 1%
   - Sentry DSN in environment variables for frontend + backend
   - Uptime monitoring: synthetic checks every 5 minutes on critical endpoints

6. **Configure CloudFront + S3**
   - S3 bucket for hostel images (private, CloudFront origin)
   - S3 bucket for frontend static assets
   - CloudFront distribution with custom domain (swd.vn)
   - SSL certificate via ACM (*.swd.vn for tenant subdomains)

7. **Setup DNS with Route 53**
   - Primary domain: `swd.vn`
   - Tenant subdomains: `*.swd.vn` -> CloudFront/ALB
   - API: `api.swd.vn`
   - Admin: `admin.swd.vn`

8. **Production database migration strategy**
   ```bash
   # scripts/db-migrate-production.sh
   #!/bin/bash
   set -euo pipefail
   echo "Creating database backup before migration..."
   aws rds create-db-snapshot --db-instance-id swd-production --db-snapshot-id "pre-migration-$(date +%s)"
   echo "Running Prisma migrations..."
   DATABASE_URL=$PRODUCTION_DB_URL npx prisma migrate deploy
   echo "Migration complete. Verifying..."
   DATABASE_URL=$PRODUCTION_DB_URL npx prisma migrate status
   ```

## Todo List

- [ ] Setup AWS account with IAM policies
- [ ] Write Terraform modules (networking, ECS, RDS, ElastiCache, S3, SQS)
- [ ] Deploy staging environment
- [ ] Configure RDS PostgreSQL Multi-AZ with backups
- [ ] Configure ElastiCache Redis
- [ ] Configure S3 + CloudFront distribution
- [ ] Configure SQS queues + Lambda workers
- [ ] Setup auto-scaling policies (CPU target 60%, 2-10 tasks)
- [ ] Configure Route 53 DNS (swd.vn, *.swd.vn, api.swd.vn)
- [ ] Setup SSL certificates via ACM
- [ ] Write GitHub Actions deploy workflow
- [ ] Write production migration script with pre-migration backup
- [ ] Setup Datadog monitoring (APM, logs, dashboards)
- [ ] Setup Sentry error tracking
- [ ] Configure CloudWatch alarms (CPU, memory, 5xx rate)
- [ ] Write health check script for post-deploy verification
- [ ] Deploy production environment
- [ ] Run smoke tests on production
- [ ] Document runbook for common operational procedures

## Success Criteria

- Staging deploys automatically on PR merge to develop
- Production deploys automatically on merge to main (after CI passes)
- Zero-downtime deployment (blue-green via ECS)
- RDS backup runs daily with 7-day retention
- Auto-scaling responds to CPU spikes within 2 minutes
- Datadog dashboards show API latency, error rate, tenant metrics
- CloudFront serves images globally < 100ms
- Health check passes after every deployment
- Monthly cost < $600 for MVP infrastructure

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Database migration failure in prod | Low | Critical | Pre-migration snapshot; tested on staging first |
| ECS task fails to start | Medium | High | Health check grace period; rollback to previous revision |
| Cost overrun from auto-scaling | Low | Medium | Max task limit (10); CloudWatch billing alarm |
| SSL certificate renewal failure | Low | High | ACM auto-renewal; alert 30 days before expiry |
| Terraform state corruption | Low | Critical | Remote state in S3 with locking via DynamoDB |

## Security Considerations

- VPC: private subnets for ECS + RDS; no public access to DB
- Security groups: ALB -> ECS only; ECS -> RDS only; no direct internet -> DB
- Secrets in AWS Secrets Manager (DB password, Stripe keys, API keys)
- IAM roles with least privilege (ECS task role, Lambda role)
- Container images scanned for vulnerabilities (ECR scan)
- Terraform state encrypted at rest in S3
- Production DB not accessible from developer machines (bastion host for emergency access)

## Next Steps

- Post-launch: monitor performance, gather user feedback, iterate
- Scale: Elasticsearch migration when 500+ hostels
- Future: multi-region deployment for Southeast Asia expansion
