---
phase: 2
title: "Database Schema - Multi-Tenant Models with RLS"
status: pending
priority: P1
effort: 24h
dependencies: [1]
blocks: [3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13]
---

# Phase 02: Database Schema - Multi-Tenant Models with RLS

## Context Links

- [Multi-tenant Architecture Research](../reports/researcher-260201-2254-multitenant-architecture.md) - RLS strategy, isolation layers
- [Hostel Booking PMS Research](../reports/researcher-260201-2254-hostel-booking-pms-research.md) - Bed-level inventory requirement
- [Tech Stack](../../docs/tech-stack.md) - PostgreSQL 16, Prisma ORM

## Overview

**Priority:** P1 - Critical Path
**Status:** Pending
**Description:** Design and implement the complete database schema with multi-tenant isolation via PostgreSQL Row-Level Security (RLS). Bed-level inventory granularity from day one. All tables include `tenant_id` with RLS policies.

## Key Insights

- Bed-level inventory is mandatory; room-level causes overbooking in dorms (research finding)
- RLS policies enforce tenant isolation at DB layer; application layer is secondary defense
- Composite indexes on `(tenant_id, created_at)` for time-series queries
- Prisma middleware auto-injects `tenant_id` on all queries
- Soft deletes with `deleted_at` timestamp for GDPR compliance + audit trail
- Multi-property support: one tenant can manage 50+ properties (hostel chain)

## Requirements

### Functional
- Tenant table with subscription tier, settings, branding
- User table with roles (CUSTOMER, HOSTEL_STAFF, HOSTEL_ADMIN, SUPER_ADMIN)
- Property hierarchy: Tenant -> Property -> Room -> Bed
- Booking model: links guests to specific beds with date ranges
- Payment records linked to bookings + tenant subscriptions
- Review system: verified-purchase-only, multi-category ratings
- Audit log: immutable record of all data mutations

### Non-Functional
- RLS policies on all tenant-scoped tables
- Query latency < 50ms for indexed queries
- Support 10K+ tenants on shared database
- Soft deletes for all user-facing data
- UUID primary keys for all tables

## Architecture

### Entity Relationship Diagram (Core)

```
Tenant (1) ──── (*) Property (1) ──── (*) Room (1) ──── (*) Bed
  │                   │                     │
  │                   │                     └── RoomAmenity
  │                   │
  │                   ├── PropertyImage
  │                   └── PropertyAmenity
  │
  ├── (*) User (1) ──── (*) Booking (1) ──── (*) BookingBed
  │         │                   │
  │         │                   ├── Payment
  │         │                   └── BookingGuest
  │         │
  │         └── (*) Review
  │
  ├── (*) Subscription
  ├── (*) Notification
  └── (*) AuditLog
```

### Key Tables

```sql
-- Core multi-tenant tables
tenants (id, name, slug, subscription_tier, settings, branding, status)
users (id, tenant_id, email, role, profile, auth_provider)
properties (id, tenant_id, name, address, coordinates, description, status)
rooms (id, tenant_id, property_id, name, type, gender_policy, capacity, base_price)
beds (id, tenant_id, room_id, label, status, position)

-- Booking engine
bookings (id, tenant_id, user_id, property_id, check_in, check_out, status, total_price)
booking_beds (id, booking_id, bed_id, check_in, check_out, price_per_night)
booking_guests (id, booking_id, guest_name, guest_email, guest_phone)

-- Financial
payments (id, tenant_id, booking_id, stripe_payment_intent_id, amount, currency, status)
subscriptions (id, tenant_id, stripe_subscription_id, tier, status, current_period_end)

-- Social
reviews (id, tenant_id, property_id, user_id, booking_id, overall_rating, category_ratings, text)

-- System
notifications (id, tenant_id, user_id, type, channel, payload, sent_at, read_at)
audit_logs (id, tenant_id, user_id, entity_type, entity_id, action, old_data, new_data, created_at)
```

### RLS Strategy

```sql
-- Enable RLS on all tenant-scoped tables
ALTER TABLE properties ENABLE ROW LEVEL SECURITY;

-- Policy: tenants can only see their own data
CREATE POLICY tenant_isolation ON properties
  USING (tenant_id = current_setting('app.current_tenant_id')::uuid);

-- Prisma middleware sets tenant context per request:
-- SET LOCAL app.current_tenant_id = '<tenant-uuid>';
```

## Related Code Files

### Create
- `apps/api/prisma/schema.prisma` - Complete Prisma schema
- `apps/api/prisma/migrations/` - Initial migration
- `apps/api/prisma/seed.ts` - Seed data (dev tenants, sample properties)
- `apps/api/src/database/prisma.service.ts` - Prisma service with tenant middleware
- `apps/api/src/database/rls-setup.sql` - RLS policies SQL
- `apps/api/src/common/middleware/tenant-context.middleware.ts` - Set tenant_id per request
- `packages/shared/src/types/database-entities.ts` - Shared entity types

### Modify
- `apps/api/src/app.module.ts` - Register database module

## Implementation Steps

1. **Design Prisma schema**
   Define all models in `schema.prisma` with:
   - UUID `id` fields (`@default(uuid())`)
   - `tenant_id` on all tenant-scoped tables
   - `created_at`, `updated_at` timestamps
   - `deleted_at` nullable for soft deletes
   - Proper relations and cascading deletes
   - Indexes on `(tenant_id, ...)` composites

2. **Create enum types**
   ```prisma
   enum UserRole { CUSTOMER HOSTEL_STAFF HOSTEL_ADMIN SUPER_ADMIN }
   enum BookingStatus { PENDING CONFIRMED CHECKED_IN CHECKED_OUT CANCELLED }
   enum RoomType { DORM PRIVATE FEMALE_DORM }
   enum SubscriptionTier { FREE PRO ENTERPRISE }
   enum PaymentStatus { PENDING SUCCEEDED FAILED REFUNDED }
   enum BedStatus { AVAILABLE OCCUPIED MAINTENANCE OUT_OF_SERVICE }
   ```

3. **Implement RLS policies**
   Write raw SQL migration for RLS:
   - Enable RLS on all tenant-scoped tables
   - Create `tenant_isolation` policy per table
   - Create `super_admin_bypass` policy for admin access
   - Test with `SET LOCAL app.current_tenant_id`

4. **Create Prisma service with tenant middleware**
   ```typescript
   // prisma.service.ts
   @Injectable()
   export class PrismaService extends PrismaClient implements OnModuleInit {
     async setTenantContext(tenantId: string) {
       await this.$executeRawUnsafe(
         `SET LOCAL app.current_tenant_id = '${tenantId}'`
       );
     }
   }
   ```

5. **Create tenant context middleware**
   NestJS middleware extracts `tenant_id` from JWT token, sets it on each DB transaction via `SET LOCAL`.

6. **Write seed script**
   Create 2-3 sample tenants with properties, rooms, beds, users for local development.

7. **Run and verify migration**
   ```bash
   npx prisma migrate dev --name init
   npx prisma db seed
   ```

8. **Write RLS integration tests**
   - Tenant A cannot read Tenant B's properties
   - Super admin can read all tenants
   - Missing tenant context returns empty results

## Todo List

- [ ] Design complete Prisma schema (all tables + relations + indexes)
- [ ] Define all enum types
- [ ] Write RLS policies SQL migration
- [ ] Implement PrismaService with tenant context middleware
- [ ] Create tenant context NestJS middleware
- [ ] Write seed script with sample data
- [ ] Run initial migration and verify
- [ ] Write RLS isolation integration tests
- [ ] Add composite indexes for performance
- [ ] Test soft delete behavior
- [ ] Document schema in shared types package

## Success Criteria

- All migrations run cleanly on fresh database
- RLS prevents cross-tenant data access (verified by test)
- Seed script creates usable dev data
- Prisma Client generates correct TypeScript types
- Query latency < 50ms for indexed lookups
- Soft delete filters work via Prisma middleware

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| RLS + Prisma incompatibility | Medium | High | Use `$executeRawUnsafe` for SET LOCAL; test thoroughly |
| Schema migration conflicts | Medium | Medium | Single developer initially; lock migration order |
| PostGIS coordinate queries slow | Low | Medium | GiST index on coordinates column |
| Prisma middleware performance | Low | Medium | Benchmark tenant context injection per request |

## Security Considerations

- RLS is primary defense; application-layer filtering is secondary
- `tenant_id` is UUID, not sequential integer (prevents enumeration)
- Audit log table has no RLS (append-only, admin-accessible)
- Sensitive fields (passport, payment refs) use per-tenant encryption key
- `deleted_at` soft delete retains data for compliance; hard delete via scheduled job after retention period

## Next Steps

- Phase 03: Auth & Authorization (uses user table, roles enum)
- Phase 05: Property & Inventory (builds on property/room/bed schema)
