---
title: "Hostel Management & Search SaaS Platform"
description: "Multi-tenant SaaS for hostel search/booking (customer) and property management (hostel staff/admin)"
status: pending
priority: P1
effort: 320h
branch: main
tags: [saas, multi-tenant, hostel, booking, pms, nextjs, nestjs, postgresql]
created: 2026-02-01
---

# Hostel Management & Search SaaS Platform

Multi-tenant SaaS with hybrid tiered architecture: customer-facing search/booking + hostel management dashboard. Vietnam launch, subscription tiers, 50+ properties per tenant support.

## Tech Stack

**Frontend:** Next.js 15 (App Router) + TypeScript + Tailwind + shadcn/ui
**Backend:** NestJS + TypeScript + Prisma ORM
**Database:** PostgreSQL 16 (RLS) + Redis 7
**Search:** PostgreSQL FTS + PostGIS (MVP) -> Elasticsearch (scale)
**Payments:** Stripe (subscriptions + booking payments)
**Cloud:** AWS (ECS Fargate, RDS, ElastiCache, S3, CloudFront, SQS, Lambda)
**Auth:** NextAuth.js (OAuth2 + credentials)

## Phases

| # | Phase | Effort | Status | Dependencies |
|---|-------|--------|--------|--------------|
| 01 | [Project Setup](phase-01-project-setup.md) | 16h | pending | None |
| 02 | [Database Schema](phase-02-database-schema.md) | 24h | pending | Phase 01 |
| 03 | [Auth & Authorization](phase-03-authentication-authorization.md) | 24h | pending | Phase 02 |
| 04 | [Tenant Management](phase-04-tenant-management.md) | 20h | pending | Phase 03 |
| 05 | [Property & Inventory](phase-05-property-inventory.md) | 28h | pending | Phase 04 |
| 06 | [Search & Filtering](phase-06-search-filtering.md) | 24h | pending | Phase 05 |
| 07 | [Booking Engine](phase-07-booking-engine.md) | 32h | pending | Phase 05, 06 |
| 08 | [Payment Integration](phase-08-payment-integration.md) | 24h | pending | Phase 04, 07 |
| 09 | [Customer Dashboard](phase-09-customer-dashboard.md) | 28h | pending | Phase 06, 07, 08 |
| 10 | [Hostel Dashboard](phase-10-hostel-dashboard.md) | 28h | pending | Phase 05, 07, 08 |
| 11 | [Notifications](phase-11-notifications.md) | 16h | pending | Phase 07, 08 |
| 12 | [Reviews & Ratings](phase-12-reviews-ratings.md) | 16h | pending | Phase 07, 09 |
| 13 | [Admin Panel](phase-13-admin-panel.md) | 20h | pending | Phase 04, 10 |
| 14 | [Testing](phase-14-testing.md) | 24h | pending | Phase 01-13 |
| 15 | [Deployment](phase-15-deployment.md) | 20h | pending | Phase 14 |

## Key Dependencies

- Stripe account + Connect setup required before Phase 08
- AWS account with appropriate IAM policies before Phase 15
- SendGrid + Twilio accounts before Phase 11
- Domain name + SSL certificate before Phase 15
- PostgreSQL 16 with PostGIS extension for Phase 06

## Research Reports

- [Multi-tenant Architecture](../reports/researcher-260201-2254-multitenant-architecture.md)
- [Hostel Booking & PMS Features](../reports/researcher-260201-2254-hostel-booking-pms-research.md)
- [Tech Stack Research](../reports/researcher-260201-1632-tech-stack-saas-hostel-platform.md)
- [Approved Tech Stack](../../docs/tech-stack.md)

## Architecture Overview

```
Customer App (Next.js)  <-->  API (NestJS)  <-->  PostgreSQL (RLS)
Hostel Dashboard (Next.js)  <-->  |               Redis (cache)
Admin Panel (Next.js)       <-->  |               S3 (files)
                                  |
                            Stripe (payments)
                            SendGrid (email)
                            Twilio (SMS)
                            SQS/Lambda (async jobs)
```
