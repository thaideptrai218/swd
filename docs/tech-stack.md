# Tech Stack - Hostel Management & Search Platform

**Multi-Tenant SaaS | Last Updated: 2026-02-01 | Status: Pending Approval**

---

## 1. Recommended Tech Stack

### Frontend: Next.js 15 (App Router) + TypeScript

| Aspect | Detail |
|--------|--------|
| Framework | Next.js 15 with App Router |
| Language | TypeScript (strict mode) |
| Styling | Tailwind CSS + shadcn/ui |
| State | React Server Components (minimal client state); Zustand for client-side where needed |
| Forms | React Hook Form + Zod validation |

**Justification:**
- Server Components reduce client JS bundle; critical for search-heavy pages
- Built-in middleware handles tenant context extraction (subdomain/path routing)
- 8/10 new SaaS products in 2026 use Next.js; largest hiring pool
- Edge Functions enable geo-routing for multi-region hostel search
- TypeScript eliminates 30-40% of type-related bugs across full stack

### Backend: NestJS + TypeScript

| Aspect | Detail |
|--------|--------|
| Framework | NestJS 10+ |
| Language | TypeScript |
| ORM | Prisma (type-safe queries, RLS integration) |
| API Style | REST (primary) + GraphQL (search/listing queries) |
| Auth | NextAuth.js (OAuth2: Google, email/password) |
| Validation | class-validator + class-transformer |

**Justification:**
- Enterprise-grade DI architecture enforces clean multi-tenant patterns
- Built-in module system maps cleanly to domain-driven design (booking, inventory, payments, tenants)
- Prisma middleware auto-injects tenant_id on all queries; prevents cross-tenant data leaks
- NestJS Guards/Interceptors handle tenant context propagation, rate limiting, audit logging
- Same language (TypeScript) across frontend + backend = shared types, reduced context switching

### Database: PostgreSQL + Redis

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Primary DB | PostgreSQL 16 (AWS RDS Multi-AZ) | Transactional data, tenant isolation via RLS |
| Cache | Redis 7 (AWS ElastiCache) | Sessions, booking availability cache, rate limiting |
| File Storage | AWS S3 + CloudFront CDN | Hostel photos, documents, static assets |

**Justification:**
- PostgreSQL Row-Level Security (RLS) enforces tenant isolation at database layer
- ACID compliance mandatory for booking/payment transactions
- Redis pub/sub powers real-time availability updates
- Composite indexes on (tenant_id, created_at) optimize time-series queries

### Search: PostgreSQL Full-Text Search (MVP) -> Elasticsearch (Scale)

| Phase | Technology | Trigger to Migrate |
|-------|-----------|-------------------|
| MVP | PostgreSQL FTS + pg_trgm + PostGIS | Launch to 500 hostels |
| Scale | Elasticsearch 8 + geo-spatial | 500+ hostels or <200ms search latency needed |

**Justification:**
- PostgreSQL FTS handles MVP search with zero additional ops overhead
- PostGIS enables geo-spatial queries (radius search, distance from landmarks) natively
- Elasticsearch migration when search latency or faceted filtering complexity exceeds PG capabilities
- Avoids Algolia ($500+/mo baseline) and Meilisearch (limited geo features)

### Payment: Stripe

| Feature | Implementation |
|---------|---------------|
| Booking payments | Stripe Payment Intents (card, Apple Pay, Google Pay) |
| Tenant subscriptions | Stripe Billing (tiered plans: free/pro/enterprise) |
| PayPal | Via Stripe dashboard (no additional code) |
| Local methods | Stripe supports 135+ currencies, local payment methods |
| PCI compliance | Stripe Elements (tokenization); zero card data stored |

**Justification:**
- Handles both booking payments (customer->hostel) and SaaS subscriptions (hostel->platform)
- Stripe Connect enables platform commission model (marketplace splits)
- PCI-DSS handled entirely by Stripe; no compliance burden on us
- Robust webhook system for async payment event processing

### Real-Time: Server-Sent Events (SSE)

| Feature | Technology |
|---------|-----------|
| Booking updates | SSE via NestJS |
| Availability notifications | SSE (server->client, unidirectional) |
| Future: Live chat | WebSocket upgrade path (only if needed) |

**Justification:**
- 95% of our real-time needs are unidirectional (server to client)
- SSE runs on HTTP/2 with better scaling characteristics than WebSockets
- No additional infrastructure (no Socket.io server, no Redis adapter for WS)
- WebSocket reserved for future bidirectional features (live chat, collaborative dashboards)

### Cloud Platform: AWS

| Service | AWS Product | Purpose |
|---------|------------|---------|
| Compute | ECS Fargate | Containerized API + web; no server management |
| Database | RDS PostgreSQL Multi-AZ | Managed DB with automatic failover |
| Cache | ElastiCache Redis | Session store, availability cache |
| Storage | S3 | Hostel photos, documents |
| CDN | CloudFront | Global image/asset delivery |
| DNS | Route 53 | Domain management, tenant subdomains |
| Secrets | Secrets Manager | Per-tenant encryption keys, API credentials |
| Queue | SQS | Async tasks: emails, reports, onboarding |
| Serverless | Lambda | Background jobs: booking confirmations, cron reports |

**Justification:**
- Industry standard for SaaS in 2026; largest ecosystem, most mature multi-tenant tooling
- ECS Fargate eliminates server ops while maintaining container flexibility
- RDS Multi-AZ provides 99.95% uptime SLA for booking-critical operations
- Single cloud (AWS) for MVP; avoid multicloud complexity until Series B

### Monitoring & Observability

| Layer | Tool | Purpose |
|-------|------|---------|
| APM + Logs | Datadog | Distributed tracing, structured logging, per-tenant metrics |
| Error tracking | Sentry | Frontend + backend error capture with tenant context |
| Uptime | AWS CloudWatch + Datadog Synthetics | Health checks, SLA monitoring |

**Justification:**
- Datadog unified platform (logs + APM + infra) = single pane of glass
- Per-tenant metric tagging critical for debugging multi-tenant issues
- Sentry captures frontend errors with user/tenant context for fast resolution
- Budget alternative: Grafana + Prometheus + Loki (self-hosted) saves ~$100/mo but adds 2-3 FTE DevOps hours/week

### Notifications

| Channel | Service |
|---------|---------|
| Email (transactional) | SendGrid |
| SMS | Twilio |
| Push notifications | OneSignal |

---

## 2. Architecture Decisions

### Multi-Tenancy Approach: Hybrid Tiered

```
Standard Tier (Free/Pro)          Premium Tier (Enterprise)
+-------------------------+       +-------------------------+
| Shared PostgreSQL DB    |       | Dedicated RDS Instance  |
| tenant_id on all rows   |       | Dedicated K8s Namespace |
| RLS policies enforced   |       | Custom SLA guarantees   |
| Shared compute (ECS)    |       | Isolated compute pods   |
+-------------------------+       +-------------------------+
```

- **Standard tier**: Single shared DB with tenant_id column filtering + PostgreSQL RLS
- **Premium tier**: Dedicated RDS instance per tenant/group; dedicated compute resources
- **Rationale**: Cost-effective for SMB hostels (standard); enterprise isolation for chains (premium)
- **Migration path**: Tenants can upgrade from standard to premium without data loss

### Data Isolation Strategy

1. **Database Layer**: RLS policies auto-filter by tenant_id; no raw SQL allowed
2. **Application Layer**: NestJS middleware extracts tenant from JWT; Prisma middleware injects tenant_id
3. **Network Layer**: VPC isolation for premium tenants; security groups whitelist access
4. **Encryption**: Per-tenant encryption keys (AWS KMS) for sensitive data (guest passports, payment refs)
5. **Audit**: Immutable audit log capturing user/tenant/resource/action/timestamp on all mutations

### Scalability Plan

| Phase | Scale | Strategy |
|-------|-------|----------|
| MVP (0-100 hostels) | Single RDS, 2 ECS tasks | Vertical scaling |
| Growth (100-1K hostels) | Read replicas, ElastiCache, SQS queues | Horizontal read scaling |
| Scale (1K-10K hostels) | DB sharding by tenant_id, Elasticsearch, multi-AZ | Full horizontal scaling |
| Enterprise (10K+) | Multi-region, dedicated DBs, CDN edge | Global distribution |

---

## 3. Trade-offs & Alternatives

### What We Are NOT Using

| Technology | Why Not |
|-----------|---------|
| **MongoDB** | Booking data is inherently relational (rooms, beds, guests, payments); ACID compliance mandatory; multi-tenant RLS not native |
| **Django/Python** | 3-4x slower than Node.js for I/O-heavy booking workloads; separate language from frontend increases context switching |
| **Go + Gin** | Superior performance but smaller hiring pool; steeper learning curve; less mature ORM ecosystem for multi-tenant patterns |
| **Vue/Nuxt** | Smaller ecosystem than React/Next.js; fewer component libraries for SaaS dashboards; smaller hiring pool |
| **Auth0/Okta** | $99+/mo baseline; unnecessary at MVP stage; NextAuth.js covers OAuth2 + session management adequately |
| **Algolia** | $500+/mo baseline; PostgreSQL FTS + PostGIS covers MVP search needs with zero additional cost |
| **Firebase** | Vendor lock-in; limited multi-tenant support; not suitable for complex relational booking data |
| **Kubernetes (EKS)** | Overkill for MVP; ECS Fargate provides container orchestration without K8s operational complexity |
| **WebSockets** | 95% of real-time needs are unidirectional; SSE is simpler, scales better on HTTP/2 |
| **Microservices** | Premature for MVP; start modular monolith, extract services when clear boundaries emerge |

### Alternative Paths (If Constraints Change)

- **Budget-constrained**: Render/Fly.io instead of AWS ($50-300/mo vs $800/mo); Grafana stack instead of Datadog
- **APAC-focused**: Razorpay for local payment compliance; consider GCP for Asia-Pacific regions
- **AI-heavy features**: Add Python FastAPI microservice for recommendation engine / dynamic pricing
- **Enterprise demand early**: Accelerate Kubernetes (EKS) adoption for namespace-level tenant isolation

---

## 4. Development Tools

### Version Control & Collaboration

| Tool | Purpose |
|------|---------|
| Git + GitHub | Source control, PR reviews, issue tracking |
| GitHub Actions | CI/CD pipelines |
| GitHub Projects | Sprint planning, task tracking |

### CI/CD Pipeline

```
Push -> Lint (ESLint + Prettier) -> Type Check (tsc) -> Unit Tests (Vitest)
     -> Integration Tests (Vitest + Testcontainers) -> Build (Docker)
     -> Deploy Staging (ECS) -> E2E Tests (Playwright) -> Deploy Production
```

| Stage | Tool |
|-------|------|
| Linting | ESLint + Prettier (auto-fix on commit via lint-staged) |
| Type checking | TypeScript compiler (strict mode) |
| Unit tests | Vitest |
| Integration tests | Vitest + Testcontainers (PostgreSQL, Redis) |
| E2E tests | Playwright |
| Build | Docker (multi-stage builds) |
| Deploy | GitHub Actions -> AWS ECS Fargate |
| Preview environments | Vercel (frontend) per PR |

### Testing Frameworks

| Type | Framework | Coverage Target |
|------|-----------|----------------|
| Unit | Vitest | 80%+ business logic |
| Integration | Vitest + Testcontainers | API endpoints, DB queries |
| E2E | Playwright | Critical user flows (search, booking, payment) |
| Load | k6 | 10K concurrent users; <500ms p95 latency |
| Security | Snyk + npm audit | Zero critical vulnerabilities |

### Code Quality

| Tool | Purpose |
|------|---------|
| ESLint | Code linting with strict TypeScript rules |
| Prettier | Code formatting (consistent style) |
| Husky + lint-staged | Pre-commit hooks (lint + format + type check) |
| commitlint | Conventional commit message enforcement |
| SonarQube (optional) | Static analysis, code smell detection |
| Snyk | Dependency vulnerability scanning |

---

## 5. Cost Estimation

### Monthly Infrastructure (Year 1 Projection)

| Service | MVP (0-100 hostels) | Growth (100-1K hostels) |
|---------|---------------------|------------------------|
| ECS Fargate (2 tasks) | $120/mo | $400/mo |
| RDS PostgreSQL (db.t3.medium, Multi-AZ) | $150/mo | $350/mo |
| ElastiCache Redis (cache.t3.micro) | $25/mo | $80/mo |
| S3 + CloudFront | $20/mo | $80/mo |
| Route 53 | $15/mo | $15/mo |
| SQS + Lambda | $5/mo | $30/mo |
| Secrets Manager | $5/mo | $15/mo |
| **AWS Subtotal** | **$340/mo** | **$970/mo** |

### Third-Party Services

| Service | MVP | Growth |
|---------|-----|--------|
| Stripe (2.9% + $0.30/txn) | Variable (pass-through) | Variable |
| Datadog (APM + Logs) | $120/mo | $300/mo |
| Sentry | $26/mo (Team) | $80/mo (Business) |
| SendGrid | $0/mo (free tier: 100/day) | $20/mo |
| Twilio SMS | $20/mo | $80/mo |
| OneSignal Push | $0/mo (free tier) | $9/mo |
| GitHub (Team) | $4/user/mo | $4/user/mo |
| Vercel (Pro) | $20/mo | $20/mo |
| Domain + SSL | $15/mo | $15/mo |
| **Services Subtotal** | **~$215/mo** | **~$540/mo** |

### Total Cost Summary

| Period | MVP Phase | Growth Phase |
|--------|----------|--------------|
| Monthly | ~$555/mo | ~$1,510/mo |
| Annual | ~$6,660/yr | ~$18,120/yr |
| **First Year Projection** | **~$10,000** | (6mo MVP + 6mo Growth) |

> **Note:** Stripe transaction fees are pass-through (deducted from booking revenue, not a platform cost). Engineering salaries ($200-300K/yr for 2-3 engineers) dwarf infrastructure costs.

---

## 6. Key Technical Constraints

1. **Bed-level inventory from day one** - Room-level causes overbooking in dorms; model beds as first-class entities
2. **No raw card data storage** - Stripe tokenization only; PCI-DSS compliance via Stripe Elements
3. **tenant_id on every table** - RLS enforcement; no exceptions; tested via integration tests
4. **Mobile-first responsive** - 60%+ traffic is mobile; Tailwind responsive utilities mandatory
5. **Modular monolith** - Start monolithic NestJS app; extract microservices only when domain boundaries are proven

---

## Unresolved Questions

1. **Hostel pricing model**: Per-booking commission vs. flat subscription tiers vs. hybrid? Affects Stripe Connect configuration.
2. **Geographic scope at launch**: Single region (EU/US) or multi-region? Impacts RDS replication, data residency (GDPR), CDN strategy.
3. **Multi-property tenants**: Can one tenant (hostel chain) manage 50+ properties? Requires property hierarchy in data model.
4. **Seasonal scaling strategy**: Auto-scaling rules for holiday booking spikes? Pre-warm or reactive?
5. **Channel manager integration**: Sync with Booking.com/Hostelworld from MVP or defer to Phase 2?
