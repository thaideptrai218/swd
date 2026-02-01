---
phase: 14
title: "Testing - Unit, Integration, E2E, Load"
status: pending
priority: P1
effort: 24h
dependencies: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13]
blocks: [15]
---

# Phase 14: Testing - Unit, Integration, E2E, Load

## Context Links

- [Tech Stack](../../docs/tech-stack.md) - Vitest, Playwright, Testcontainers, k6
- [Phase 01](phase-01-project-setup-repo-tooling-docker-cicd.md) - CI/CD pipeline runs tests

## Overview

**Priority:** P1 - Critical Path
**Status:** Pending
**Description:** Comprehensive testing strategy: unit tests (Vitest, 80%+ coverage for business logic), integration tests (Vitest + Testcontainers for API + DB), E2E tests (Playwright for critical user flows), and load tests (k6 for booking concurrency). RLS isolation tests are critical.

## Key Insights

- RLS isolation is the #1 security test: tenant A must never read tenant B's data
- Booking concurrency is #1 reliability test: zero double-bookings under load
- Testcontainers spins up real PostgreSQL + Redis for integration tests (no mocks)
- E2E tests cover critical revenue paths: search -> book -> pay -> confirm
- Load test: 100 concurrent booking attempts on same bed -> exactly 1 succeeds

## Requirements

### Functional
- Unit tests: business logic, validators, helpers, guards, services (mocked deps)
- Integration tests: API endpoints with real DB (Testcontainers), tenant isolation
- E2E tests: full user flows via browser (Playwright)
- Load tests: concurrent booking, search under load
- Security tests: RLS bypass attempts, RBAC enforcement

### Non-Functional
- Unit test coverage: 80%+ on business logic (services, guards, validators)
- Integration test coverage: all API endpoints
- E2E: 5 critical flows fully covered
- Load: 100 concurrent users, <500ms p95 latency
- CI pipeline: all tests pass in < 10 minutes

## Architecture

### Test Pyramid

```
          ┌─────────┐
          │  E2E    │  5 critical flows (Playwright)
          │ (few)   │
         ┌┴─────────┴┐
         │Integration │  All API endpoints (Vitest + Testcontainers)
         │ (moderate) │
        ┌┴────────────┴┐
        │  Unit Tests   │  Services, guards, validators (Vitest)
        │  (many)       │
        └───────────────┘
              │
        ┌─────┴─────┐
        │ Load Tests │  Booking concurrency (k6)
        └───────────┘
```

### Test Infrastructure

```
CI Pipeline:
├── Lint + Type Check (parallel)
├── Unit Tests (Vitest, no external deps)
├── Integration Tests (Vitest + Testcontainers: PG + Redis)
├── Build (Docker images)
├── E2E Tests (Playwright against staging containers)
└── Load Tests (k6, on-demand / nightly)
```

## Related Code Files

### Create
- `apps/api/test/setup/test-database.ts` - Testcontainers PostgreSQL setup
- `apps/api/test/setup/test-redis.ts` - Testcontainers Redis setup
- `apps/api/test/setup/test-tenant-factory.ts` - Create test tenants
- `apps/api/test/setup/test-booking-factory.ts` - Create test bookings
- `apps/api/test/unit/modules/auth/auth.service.spec.ts`
- `apps/api/test/unit/modules/booking/booking.service.spec.ts`
- `apps/api/test/unit/modules/booking/availability.service.spec.ts`
- `apps/api/test/unit/modules/tenant/feature-gate.guard.spec.ts`
- `apps/api/test/unit/modules/review/review.service.spec.ts`
- `apps/api/test/integration/rls-isolation.spec.ts` - Critical
- `apps/api/test/integration/booking-flow.spec.ts`
- `apps/api/test/integration/auth-flow.spec.ts`
- `apps/api/test/integration/search.spec.ts`
- `apps/api/test/integration/payment-webhook.spec.ts`
- `apps/web/test/e2e/search-and-book.spec.ts`
- `apps/web/test/e2e/hostel-dashboard.spec.ts`
- `apps/web/test/e2e/auth-flow.spec.ts`
- `apps/web/test/e2e/review-submission.spec.ts`
- `apps/web/test/e2e/admin-panel.spec.ts`
- `apps/api/test/load/booking-concurrency.k6.js`
- `apps/api/test/load/search-performance.k6.js`
- `apps/web/playwright.config.ts`

### Modify
- `.github/workflows/ci.yml` - Add test stages
- `turbo.json` - Add test pipeline configuration
- `apps/api/vitest.config.ts` - Test configuration
- `apps/web/vitest.config.ts` - Frontend unit test config

## Implementation Steps

1. **Setup test infrastructure**
   ```typescript
   // test-database.ts
   import { PostgreSqlContainer } from '@testcontainers/postgresql';

   export async function setupTestDb() {
     const container = await new PostgreSqlContainer('postgis/postgis:16-3.4')
       .withDatabase('swd_test')
       .start();
     // Run migrations
     await execSync(`DATABASE_URL=${container.getConnectionUri()} npx prisma migrate deploy`);
     return container;
   }
   ```

2. **Write RLS isolation tests (CRITICAL)**
   ```typescript
   describe('RLS Tenant Isolation', () => {
     it('tenant A cannot read tenant B properties', async () => {
       const tenantA = await createTestTenant();
       const tenantB = await createTestTenant();
       const property = await createTestProperty(tenantB.id);

       // Set context to tenant A
       await prisma.$executeRawUnsafe(`SET LOCAL app.current_tenant_id = '${tenantA.id}'`);
       const results = await prisma.property.findMany();

       expect(results).toHaveLength(0); // Tenant A sees nothing from B
     });

     it('tenant cannot update another tenant data', async () => { ... });
     it('super admin bypasses RLS', async () => { ... });
     it('missing tenant context returns empty results', async () => { ... });
   });
   ```

3. **Write booking concurrency tests**
   ```typescript
   describe('Booking Concurrency', () => {
     it('only one booking succeeds for same bed + dates', async () => {
       const bed = await createTestBed();
       const dates = { checkIn: '2026-03-01', checkOut: '2026-03-03' };

       // 10 parallel booking attempts
       const results = await Promise.allSettled(
         Array(10).fill(null).map(() => bookingService.createBooking({
           bedIds: [bed.id], ...dates, userId: createTestUser().id
         }))
       );

       const succeeded = results.filter(r => r.status === 'fulfilled');
       const failed = results.filter(r => r.status === 'rejected');
       expect(succeeded).toHaveLength(1);
       expect(failed).toHaveLength(9);
     });
   });
   ```

4. **Write E2E tests (Playwright)**
   ```typescript
   // search-and-book.spec.ts
   test('customer can search, select, and book a hostel', async ({ page }) => {
     await page.goto('/');
     await page.fill('[data-testid="search-location"]', 'Ho Chi Minh');
     await page.fill('[data-testid="search-checkin"]', '2026-03-01');
     await page.fill('[data-testid="search-checkout"]', '2026-03-03');
     await page.click('[data-testid="search-submit"]');

     // Results page
     await expect(page.locator('[data-testid="property-card"]')).toHaveCount.greaterThan(0);
     await page.click('[data-testid="property-card"]:first-child');

     // Property detail
     await page.click('[data-testid="book-now"]');

     // Checkout
     await page.fill('[data-testid="guest-name"]', 'Test User');
     // Stripe test card via iframe
     await page.click('[data-testid="submit-payment"]');

     // Confirmation
     await expect(page.locator('[data-testid="booking-confirmed"]')).toBeVisible();
   });
   ```

5. **Write load tests (k6)**
   ```javascript
   // booking-concurrency.k6.js
   import http from 'k6/http';
   export const options = {
     scenarios: {
       concurrent_bookings: {
         executor: 'shared-iterations',
         vus: 100,
         iterations: 100,
         maxDuration: '30s',
       },
     },
     thresholds: {
       http_req_duration: ['p(95)<500'],
     },
   };
   export default function () {
     const res = http.post(`${API_URL}/bookings`, JSON.stringify({
       bedIds: [BED_ID], checkIn: '2026-04-01', checkOut: '2026-04-03',
     }), { headers: { Authorization: `Bearer ${TOKEN}` } });
     check(res, { 'status is 201 or 409': (r) => [201, 409].includes(r.status) });
   }
   ```

6. **Write unit tests for critical services**
   - AuthService: login, register, token generation, password hashing
   - BookingService: availability check, price calculation, cancellation refund
   - AvailabilityService: date overlap detection, bed filtering
   - FeatureGateGuard: tier checks, cache behavior
   - ReviewService: validation rules, aggregation calculation

7. **Write integration tests for API endpoints**
   - Auth: register, login, refresh, protected routes
   - Property CRUD: create, read, update, delete with tenant isolation
   - Booking: full lifecycle (create, confirm, check-in, check-out, cancel)
   - Payment: webhook handling (mock Stripe events)
   - Search: text search, geo filter, availability filter

8. **Configure CI pipeline for all test stages**
   ```yaml
   # ci.yml additions
   - name: Unit Tests
     run: npx turbo test:unit
   - name: Integration Tests
     run: npx turbo test:integration
     services:
       postgres: { image: postgis/postgis:16-3.4 }
       redis: { image: redis:7-alpine }
   - name: E2E Tests
     run: npx playwright test
   ```

## Todo List

- [ ] Setup Testcontainers for PostgreSQL + Redis
- [ ] Create test factories (tenant, user, property, booking)
- [ ] Write RLS isolation tests (cross-tenant read/write prevention)
- [ ] Write booking concurrency tests (parallel attempts)
- [ ] Write auth service unit tests
- [ ] Write booking service unit tests
- [ ] Write availability service unit tests
- [ ] Write feature gate guard unit tests
- [ ] Write API integration tests (auth, property, booking, search, payment)
- [ ] Write Playwright E2E tests (search+book, dashboard, auth, review, admin)
- [ ] Write k6 load tests (booking concurrency, search performance)
- [ ] Configure Vitest for unit + integration
- [ ] Configure Playwright
- [ ] Update CI pipeline with all test stages
- [ ] Achieve 80%+ coverage on business logic

## Success Criteria

- RLS isolation tests pass: zero cross-tenant data leaks
- Booking concurrency test: exactly 1 success out of N parallel attempts
- Unit test coverage > 80% on services, guards, validators
- All API integration tests pass with real DB
- E2E tests pass for 5 critical flows
- Load test: 100 concurrent users, p95 < 500ms
- CI pipeline completes in < 10 minutes

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Testcontainers slow on CI | Medium | Medium | Cache Docker images; parallel test suites |
| E2E tests flaky | High | Medium | Retry mechanism; deterministic test data; wait-for helpers |
| Stripe test mode limitations | Low | Medium | Mock webhooks; use Stripe test clocks |
| Load test environment differs from prod | Medium | Low | Run load tests on staging (same infra) |

## Security Considerations

- Test credentials never match production (separate Stripe test keys)
- Test database wiped between test suites (no data leakage)
- E2E tests use test user accounts with predictable credentials
- Load test runs only in isolated environment (not production)

## Next Steps

- Phase 15: Deployment (CI/CD runs all tests before deploy)
