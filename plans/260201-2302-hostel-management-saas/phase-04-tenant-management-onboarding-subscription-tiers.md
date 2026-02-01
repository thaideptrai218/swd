---
phase: 4
title: "Tenant Management - Onboarding & Subscription Tiers"
status: pending
priority: P1
effort: 20h
dependencies: [3]
blocks: [5, 8, 10, 13]
---

# Phase 04: Tenant Management - Onboarding & Subscription Tiers

## Context Links

- [Multi-tenant Architecture](../reports/researcher-260201-2254-multitenant-architecture.md) - Onboarding pipeline, tiered provisioning
- [Tech Stack](../../docs/tech-stack.md) - Stripe Billing for subscriptions
- [Phase 03](phase-03-authentication-authorization-nextauth-rbac.md) - Auth for admin registration

## Overview

**Priority:** P1 - Critical Path
**Status:** Pending
**Description:** Implement tenant lifecycle: registration, onboarding wizard, subscription tier management (FREE/PRO/ENTERPRISE), settings/branding configuration, and tenant admin account creation.

## Key Insights

- Standard tier onboarding should complete in < 30 seconds (research)
- Onboarding wizard reduces drop-off: guided steps > empty dashboard
- Subscription tiers map to feature gates + resource limits
- Stripe Billing handles subscription lifecycle (create, upgrade, downgrade, cancel)
- Tenant slug used for subdomain routing (e.g., `hostel-name.swd.vn`)

## Requirements

### Functional
- Tenant registration: name, slug (unique), admin email, initial tier
- Onboarding wizard: admin profile -> property basics -> room setup -> payment method
- Subscription tiers: FREE (1 property, 20 beds), PRO (10 properties, 500 beds), ENTERPRISE (unlimited)
- Tier feature gates: FREE (basic booking), PRO (analytics, notifications), ENTERPRISE (API access, custom branding)
- Tenant settings: timezone (Asia/Ho_Chi_Minh default), currency (VND), language (vi/en)
- Tenant branding: logo, primary color, custom domain (ENTERPRISE)
- Tenant status lifecycle: TRIAL -> ACTIVE -> SUSPENDED -> DEACTIVATED

### Non-Functional
- Registration to first dashboard < 30s
- Slug validation < 100ms
- Feature gate checks cached in Redis (< 1ms)

## Architecture

### Subscription Tiers

| Feature | FREE | PRO | ENTERPRISE |
|---------|------|-----|------------|
| Properties | 1 | 10 | Unlimited |
| Beds | 20 | 500 | Unlimited |
| Staff accounts | 2 | 20 | Unlimited |
| Analytics | Basic | Advanced | Custom |
| Notifications | Email only | Email + SMS | All channels |
| API access | No | Read-only | Full |
| Custom branding | No | Logo only | Full white-label |
| Support | Community | Email | Dedicated |
| Price (monthly) | Free | $29/mo | $99/mo |

### Onboarding Flow

```
Register -> Verify Email -> Onboarding Wizard
                              ├── Step 1: Hostel Profile (name, address, description)
                              ├── Step 2: Room Setup (room types, bed count)
                              ├── Step 3: Pricing (base rates)
                              └── Step 4: Payment Method (Stripe) [PRO/ENTERPRISE]
                                     -> Dashboard (with sample data)
```

## Related Code Files

### Create
- `apps/api/src/modules/tenant/tenant.module.ts`
- `apps/api/src/modules/tenant/tenant.controller.ts`
- `apps/api/src/modules/tenant/tenant.service.ts`
- `apps/api/src/modules/tenant/dto/create-tenant.dto.ts`
- `apps/api/src/modules/tenant/dto/update-tenant-settings.dto.ts`
- `apps/api/src/modules/tenant/guards/feature-gate.guard.ts`
- `apps/api/src/modules/tenant/decorators/feature-gate.decorator.ts`
- `apps/api/src/modules/subscription/subscription.module.ts`
- `apps/api/src/modules/subscription/subscription.service.ts`
- `apps/web/src/app/(onboarding)/` - Onboarding wizard pages
- `packages/shared/src/types/tenant-types.ts`
- `packages/shared/src/constants/subscription-tiers.ts`

### Modify
- `apps/api/src/app.module.ts` - Import TenantModule, SubscriptionModule
- `apps/api/prisma/schema.prisma` - Verify tenant + subscription models

## Implementation Steps

1. **Create TenantModule in NestJS**
   - CRUD endpoints for tenant management
   - Slug uniqueness validation
   - Settings update (timezone, currency, language)
   - Branding upload (logo to S3)

2. **Implement subscription service**
   ```typescript
   @Injectable()
   export class SubscriptionService {
     async createSubscription(tenantId: string, tier: SubscriptionTier) {
       const stripeSubscription = await this.stripe.subscriptions.create({
         customer: tenant.stripeCustomerId,
         items: [{ price: TIER_PRICE_IDS[tier] }],
       });
       // Store in DB
     }
     async checkFeatureGate(tenantId: string, feature: string): Promise<boolean> {
       // Check Redis cache first, then DB
     }
   }
   ```

3. **Create feature gate guard**
   ```typescript
   @Injectable()
   export class FeatureGateGuard implements CanActivate {
     async canActivate(context: ExecutionContext): boolean {
       const feature = this.reflector.get<string>('feature', context.getHandler());
       const tenantId = request.user.tenantId;
       return this.subscriptionService.checkFeatureGate(tenantId, feature);
     }
   }
   // Usage: @FeatureGate('analytics') on controller methods
   ```

4. **Implement onboarding wizard (Next.js)**
   - Multi-step form with React Hook Form + Zod
   - Progress indicator (step 1/4)
   - Each step saves to API (no data loss on page refresh)
   - Final step creates Stripe customer + subscription (if paid tier)

5. **Tenant settings management**
   - Timezone picker (default Asia/Ho_Chi_Minh for Vietnam)
   - Currency selector (VND default; support USD, EUR)
   - Language toggle (Vietnamese/English)
   - Branding: logo upload (S3), primary color picker

6. **Redis caching for feature gates**
   - Cache tier features on login and subscription change
   - Key: `tenant:{id}:features` with 1h TTL
   - Invalidate on subscription upgrade/downgrade

7. **Tenant lifecycle management**
   - TRIAL: 14-day free trial of PRO features
   - ACTIVE: paid subscription confirmed
   - SUSPENDED: payment failed (3 retries via Stripe)
   - DEACTIVATED: admin action or prolonged non-payment

## Todo List

- [ ] Create TenantModule (controller, service, DTOs)
- [ ] Implement tenant registration endpoint
- [ ] Add slug uniqueness validation
- [ ] Create SubscriptionModule with Stripe Billing integration
- [ ] Define tier limits in shared constants
- [ ] Implement FeatureGateGuard + @FeatureGate decorator
- [ ] Build onboarding wizard UI (4 steps)
- [ ] Implement tenant settings CRUD
- [ ] Add branding upload to S3
- [ ] Setup Redis caching for feature gates
- [ ] Implement tenant lifecycle state machine
- [ ] Write Stripe webhook handler for subscription events
- [ ] Write tests for feature gate logic
- [ ] Write tests for onboarding flow

## Success Criteria

- New tenant can register and reach dashboard in < 30s
- Subscription tiers correctly gate features (verified by test)
- Stripe webhook handles payment success/failure/cancel
- Feature gate cache invalidates on tier change
- Onboarding wizard saves progress between steps
- Tenant settings (timezone, currency) propagate to all tenant data

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Stripe webhook delivery failure | Medium | High | Idempotent handlers; retry logic; webhook signature verification |
| Slug collision at scale | Low | Low | Unique DB constraint + pre-check |
| Feature gate cache stale | Low | Medium | Invalidate on subscription webhook; short TTL |
| Onboarding drop-off | Medium | Medium | Auto-save per step; resume capability |

## Security Considerations

- Stripe webhook signature verification prevents spoofed events
- Tenant slug validated against reserved words (admin, api, www, etc.)
- Only HOSTEL_ADMIN can modify tenant settings
- Only SUPER_ADMIN can deactivate tenants
- Subscription data encrypted; Stripe handles PCI compliance

## Next Steps

- Phase 05: Property & Inventory (uses tenant context + feature gates)
- Phase 08: Payment Integration (extends Stripe setup from this phase)
