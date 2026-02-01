---
phase: 13
title: "Admin Panel - Super Admin Tenant Oversight"
status: pending
priority: P2
effort: 20h
dependencies: [4, 10]
blocks: []
---

# Phase 13: Admin Panel - Super Admin Tenant Oversight

## Context Links

- [Multi-tenant Architecture](../reports/researcher-260201-2254-multitenant-architecture.md) - Control plane, tenant management
- [Phase 04](phase-04-tenant-management-onboarding-subscription-tiers.md) - Tenant lifecycle
- [Phase 10](phase-10-hostel-dashboard-inventory-bookings-reports.md) - Dashboard patterns (reuse components)

## Overview

**Priority:** P2 - Medium
**Status:** Pending
**Description:** Build super admin panel for platform operators. Features: tenant management (view all, suspend, deactivate), platform-wide analytics, subscription management, review moderation queue, system health monitoring, and user management. Accessible only by SUPER_ADMIN role.

## Key Insights

- Admin panel is the "control plane" separate from application logic
- Reuse dashboard components (data tables, charts) from Phase 10
- Impersonation: admin can "login as" tenant for debugging (with audit trail)
- Platform metrics: MRR, churn rate, tenant growth, booking volume
- Admin panel should be minimal at MVP; expand based on operational needs

## Requirements

### Functional
- **Tenant overview:** List all tenants with status, tier, property count, booking volume
- **Tenant detail:** View tenant info, subscription, properties, revenue, action buttons
- **Tenant actions:** Activate, suspend, deactivate, upgrade/downgrade tier, impersonate
- **Platform analytics:** MRR, total bookings, active tenants, new signups, churn
- **User management:** Search users across tenants, view profile, suspend/ban
- **Review moderation:** Queue of flagged reviews, approve/hide/remove actions
- **System health:** API response times, error rates, queue depths, DB connections
- **Audit log viewer:** Search audit trail by tenant, user, action, date range

### Non-Functional
- Admin pages load < 2s
- Tenant list supports 10K+ tenants with virtual scrolling
- Impersonation creates full audit trail
- Admin panel accessible only from allow-listed IPs (optional)

## Architecture

### Admin Page Structure

```
apps/web/src/app/(admin)/
├── layout.tsx                    # Admin layout (distinct from hostel dashboard)
├── page.tsx                      # Platform overview
├── tenants/
│   ├── page.tsx                  # Tenant list
│   └── [id]/page.tsx             # Tenant detail
├── users/page.tsx                # User search
├── moderation/page.tsx           # Review moderation queue
├── analytics/page.tsx            # Platform analytics
├── audit-log/page.tsx            # Audit log viewer
└── system/page.tsx               # System health
```

### Impersonation Flow

```
Super Admin -> "Impersonate" button on tenant detail
   │
   ├── API creates impersonation session (audit logged)
   ├── New JWT issued with: { userId: admin.id, impersonatingTenantId: tenant.id }
   ├── RLS context set to impersonated tenant
   ├── Admin sees hostel dashboard as if they were tenant admin
   └── "Exit impersonation" banner always visible
```

## Related Code Files

### Create
- `apps/web/src/app/(admin)/layout.tsx`
- `apps/web/src/app/(admin)/page.tsx` - Platform overview
- `apps/web/src/app/(admin)/tenants/page.tsx` - Tenant list
- `apps/web/src/app/(admin)/tenants/[id]/page.tsx` - Tenant detail
- `apps/web/src/app/(admin)/users/page.tsx` - User management
- `apps/web/src/app/(admin)/moderation/page.tsx` - Review moderation
- `apps/web/src/app/(admin)/analytics/page.tsx` - Platform analytics
- `apps/web/src/app/(admin)/audit-log/page.tsx` - Audit log viewer
- `apps/api/src/modules/admin/admin.module.ts`
- `apps/api/src/modules/admin/admin.controller.ts`
- `apps/api/src/modules/admin/admin.service.ts`
- `apps/api/src/modules/admin/services/impersonation.service.ts`
- `apps/api/src/modules/admin/services/platform-analytics.service.ts`
- `apps/api/src/modules/admin/dto/tenant-action.dto.ts`

### Modify
- `apps/api/src/app.module.ts` - Import AdminModule
- `apps/web/src/middleware.ts` - Admin route protection (SUPER_ADMIN only)
- `apps/api/src/modules/auth/strategies/jwt.strategy.ts` - Handle impersonation JWT

## Implementation Steps

1. **Create AdminModule with SUPER_ADMIN guard**
   - All endpoints protected by `@Roles(UserRole.SUPER_ADMIN)`
   - Bypass RLS for cross-tenant queries
   - Audit log every admin action

2. **Build tenant list page**
   - Server-side paginated data table
   - Columns: name, slug, tier, status, properties, beds, bookings (30d), created
   - Filters: status, tier, date range
   - Search: name, slug, admin email
   - Actions: view detail, suspend, activate

3. **Build tenant detail page**
   - Tenant info card (name, slug, admin, created, status)
   - Subscription info (tier, billing, next payment)
   - Properties table (name, beds, occupancy)
   - Recent bookings
   - Revenue chart (last 12 months)
   - Action buttons: suspend, deactivate, impersonate, change tier

4. **Implement impersonation**
   ```typescript
   @Injectable()
   export class ImpersonationService {
     async impersonate(adminUserId: string, tenantId: string) {
       await this.auditLog.create({
         userId: adminUserId,
         action: 'IMPERSONATE_START',
         entityType: 'TENANT',
         entityId: tenantId,
       });
       return this.authService.generateJwt({
         userId: adminUserId,
         tenantId,
         role: UserRole.HOSTEL_ADMIN,
         impersonating: true,
       });
     }
   }
   ```

5. **Build platform analytics**
   ```typescript
   async getPlatformMetrics(): Promise<PlatformMetrics> {
     const [mrr, bookings, tenants, churn] = await Promise.all([
       this.calculateMRR(),           // Sum of active subscription amounts
       this.getBookingVolume(30),     // Last 30 days
       this.getTenantGrowth(),        // New signups over time
       this.calculateChurn(),          // Tenants cancelled / total
     ]);
     return { mrr, bookings, tenants, churn };
   }
   ```

6. **Build review moderation queue**
   - List flagged reviews with tenant name, property, review text, flagged reason
   - Actions: approve (keep published), hide (remove from public), remove (delete)
   - Moderation action logged in audit trail

7. **Build audit log viewer**
   - Searchable table: timestamp, user, tenant, action, entity, details
   - Filters: tenant, user, action type, date range
   - Export to CSV

8. **Build system health page** (optional MVP)
   - API response time (p50, p95, p99) from Datadog
   - Error rate trend
   - Database connection pool usage
   - SQS queue depth
   - Redis memory usage

## Todo List

- [ ] Create AdminModule with SUPER_ADMIN-only guards
- [ ] Build tenant list page with pagination + search + filters
- [ ] Build tenant detail page with subscription + stats
- [ ] Implement tenant actions (suspend, activate, deactivate, tier change)
- [ ] Implement impersonation service with audit trail
- [ ] Build platform analytics dashboard (MRR, bookings, growth, churn)
- [ ] Build review moderation queue
- [ ] Build audit log viewer with search + filters
- [ ] Build user management (search, suspend, ban)
- [ ] Add impersonation banner + exit button
- [ ] Write impersonation security tests
- [ ] Write admin action audit trail tests

## Success Criteria

- Super admin can list, search, and filter all tenants
- Tenant actions (suspend/activate/deactivate) change status correctly
- Impersonation creates JWT with tenant context + audit trail
- Platform analytics show correct MRR, booking volume, growth
- Review moderation queue processes flagged reviews
- Audit log captures all admin actions with full context
- Non-SUPER_ADMIN users cannot access admin routes

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Impersonation abuse | Low | Critical | Full audit trail; alert on impersonation; review access |
| Admin panel exposed publicly | Low | Critical | Route protection; IP allowlist; 2FA for admin |
| Cross-tenant data leak via admin queries | Low | High | Explicit RLS bypass only in admin service; audit logged |
| Analytics query slow on large dataset | Medium | Low | Materialized views; nightly batch computation |

## Security Considerations

- SUPER_ADMIN role requires 2FA (future enhancement)
- All admin actions logged in immutable audit trail
- Impersonation session has 1h expiry; no refresh
- Admin panel behind separate auth flow (consider IP allowlisting)
- RLS bypass is explicit and audited; never implicit
- Principle of least privilege: admin actions require explicit confirmation

## Next Steps

- Phase 14: Testing (admin flow tests)
- Phase 15: Deployment (admin panel same deployment; route-based separation)
