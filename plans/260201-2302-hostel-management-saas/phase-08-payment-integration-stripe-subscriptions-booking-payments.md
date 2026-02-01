---
phase: 8
title: "Payment Integration - Stripe Subscriptions + Booking Payments"
status: pending
priority: P1
effort: 24h
dependencies: [4, 7]
blocks: [9, 10]
---

# Phase 08: Payment Integration - Stripe Subscriptions + Booking Payments

## Context Links

- [Tech Stack](../../docs/tech-stack.md) - Stripe for both subscription + booking payments
- [Hostel Booking PMS Research](../reports/researcher-260201-2254-hostel-booking-pms-research.md) - Payment flow, PCI compliance
- [Phase 04](phase-04-tenant-management-onboarding-subscription-tiers.md) - Stripe Billing setup
- [Phase 07](phase-07-booking-engine-availability-reservations-calendar.md) - Booking payment flow

## Overview

**Priority:** P1 - Critical Path
**Status:** Pending
**Description:** Implement dual payment flows: (1) SaaS subscription billing for tenants via Stripe Billing, and (2) booking payments from customers via Stripe Payment Intents with Stripe Connect for marketplace splits. PCI-DSS compliance via Stripe Elements (zero card data stored).

## Key Insights

- Two distinct payment flows: tenant subscriptions (B2B) + booking payments (B2C)
- Stripe Connect enables platform commission model (platform takes % of booking)
- Pre-authorization on booking; capture on check-in reduces fraud/chargebacks
- Webhook-driven architecture: all payment state changes via Stripe webhooks
- Never store card data; Stripe Elements handles PCI compliance
- VND (Vietnamese Dong) support: Stripe supports VND; minimum charge 10,000 VND

## Requirements

### Functional
- **Subscriptions:** Create, upgrade, downgrade, cancel tenant subscriptions
- **Booking payments:** Authorize on booking, capture on check-in, refund on cancellation
- **Stripe Connect:** Onboard tenant as Connected Account; split payment (platform fee + hostel payout)
- **Payment methods:** Card (Visa, MC, JCB), Apple Pay, Google Pay, bank transfers (VN)
- **Invoicing:** Generate PDF invoices for subscriptions + bookings
- **Webhook handling:** payment_intent.succeeded, subscription.updated, charge.refunded, etc.
- **Payout management:** View payout history, configure payout schedule

### Non-Functional
- Payment processing < 5s end-to-end
- Webhook processing < 2s per event
- Idempotent webhook handlers (handle duplicate deliveries)
- Zero card data stored on platform (PCI-DSS Level 1 via Stripe)

## Architecture

### Payment Flow (Booking)

```
Customer                    Platform API              Stripe
  │                            │                        │
  ├── Select beds/dates ───────┤                        │
  │                            ├── Create PaymentIntent │
  │                            │   (amount, currency,   │
  │                            │    connected_account,  │
  │                            │    application_fee)    │
  │                            │                   ─────┤
  │   <── client_secret ───────┤   <── PI object ───────┤
  │                            │                        │
  ├── Stripe Elements ─────────┼────────────────────────┤
  │   (card input, confirm)    │                        │
  │                            │                        │
  │                            │   <── Webhook: ────────┤
  │                            │   payment_intent.      │
  │                            │   succeeded            │
  │                            ├── Update booking ──────┤
  │                            │   status = CONFIRMED   │
  │   <── Confirmation ────────┤                        │
```

### Stripe Connect Model

```
Platform (swd)
  ├── Application fee: 5-10% of booking amount
  └── Connected Account (hostel tenant)
       └── Receives: booking amount - platform fee
           Payouts: weekly to tenant bank account
```

## Related Code Files

### Create
- `apps/api/src/modules/payment/payment.module.ts`
- `apps/api/src/modules/payment/payment.controller.ts`
- `apps/api/src/modules/payment/payment.service.ts`
- `apps/api/src/modules/payment/services/stripe-subscription.service.ts`
- `apps/api/src/modules/payment/services/stripe-booking-payment.service.ts`
- `apps/api/src/modules/payment/services/stripe-connect.service.ts`
- `apps/api/src/modules/payment/controllers/webhook.controller.ts`
- `apps/api/src/modules/payment/dto/create-payment-intent.dto.ts`
- `apps/web/src/components/payment/stripe-checkout-form.tsx`
- `apps/web/src/components/payment/subscription-plans.tsx`
- `packages/shared/src/types/payment-types.ts`
- `packages/shared/src/constants/stripe-price-ids.ts`

### Modify
- `apps/api/src/app.module.ts` - Import PaymentModule
- `apps/api/src/modules/booking/booking.service.ts` - Integrate payment creation
- `apps/api/src/modules/tenant/tenant.service.ts` - Stripe customer/connect creation

## Implementation Steps

1. **Setup Stripe SDK and configuration**
   ```typescript
   // payment.module.ts
   @Module({
     providers: [{
       provide: 'STRIPE',
       useFactory: () => new Stripe(process.env.STRIPE_SECRET_KEY, {
         apiVersion: '2024-12-18.acacia',
       }),
     }],
   })
   ```

2. **Implement Stripe Connect onboarding**
   ```typescript
   async onboardTenant(tenantId: string): Promise<string> {
     const account = await this.stripe.accounts.create({
       type: 'express',
       country: 'VN',
       capabilities: { card_payments: { requested: true }, transfers: { requested: true } },
     });
     // Store account.id in tenant record
     const link = await this.stripe.accountLinks.create({
       account: account.id,
       type: 'account_onboarding',
       return_url: `${FRONTEND_URL}/dashboard/settings/payments`,
       refresh_url: `${FRONTEND_URL}/dashboard/settings/payments/refresh`,
     });
     return link.url;
   }
   ```

3. **Implement booking payment (Payment Intents)**
   ```typescript
   async createBookingPayment(bookingId: string) {
     const booking = await this.bookingService.findOne(bookingId);
     const tenant = booking.property.tenant;
     const paymentIntent = await this.stripe.paymentIntents.create({
       amount: booking.totalPrice, // in smallest currency unit (VND is already integer)
       currency: 'vnd',
       capture_method: 'manual', // authorize only; capture on check-in
       application_fee_amount: Math.round(booking.totalPrice * 0.08), // 8% platform fee
       transfer_data: { destination: tenant.stripeConnectAccountId },
       metadata: { bookingId, tenantId: tenant.id },
     });
     return { clientSecret: paymentIntent.client_secret };
   }
   ```

4. **Implement subscription management**
   - Create subscription on tenant onboarding (Phase 04 integration)
   - Upgrade/downgrade via proration
   - Cancel with grace period (end of billing cycle)
   - Dunning: Stripe auto-retries failed payments (3 attempts)

5. **Implement webhook controller**
   ```typescript
   @Controller('webhooks')
   export class WebhookController {
     @Post('stripe')
     async handleStripeWebhook(@Req() req: RawBodyRequest<Request>) {
       const sig = req.headers['stripe-signature'];
       const event = this.stripe.webhooks.constructEvent(req.rawBody, sig, WEBHOOK_SECRET);

       switch (event.type) {
         case 'payment_intent.succeeded':
           await this.paymentService.handlePaymentSuccess(event.data.object);
           break;
         case 'payment_intent.payment_failed':
           await this.paymentService.handlePaymentFailure(event.data.object);
           break;
         case 'customer.subscription.updated':
           await this.subscriptionService.handleSubscriptionUpdate(event.data.object);
           break;
         case 'invoice.payment_failed':
           await this.subscriptionService.handleInvoiceFailure(event.data.object);
           break;
       }
       return { received: true };
     }
   }
   ```

6. **Build Stripe Elements checkout form**
   ```tsx
   // stripe-checkout-form.tsx
   const StripeCheckoutForm = ({ clientSecret, onSuccess }) => {
     const stripe = useStripe();
     const elements = useElements();
     const handleSubmit = async (e) => {
       const { error } = await stripe.confirmPayment({
         elements,
         confirmParams: { return_url: `${FRONTEND_URL}/booking/confirmation` },
       });
       if (error) setError(error.message);
     };
     return (
       <form onSubmit={handleSubmit}>
         <PaymentElement />
         <button type="submit">Pay Now</button>
       </form>
     );
   };
   ```

7. **Implement capture on check-in**
   ```typescript
   async capturePayment(bookingId: string) {
     const payment = await this.findByBookingId(bookingId);
     await this.stripe.paymentIntents.capture(payment.stripePaymentIntentId);
     // Update payment status to SUCCEEDED
   }
   ```

8. **Implement refund on cancellation**
   - Calculate refund amount based on cancellation policy (from Phase 07)
   - Create Stripe refund (full or partial)
   - Update payment record

## Todo List

- [ ] Setup Stripe SDK with configuration module
- [ ] Implement Stripe Connect onboarding flow
- [ ] Implement PaymentIntent creation for bookings
- [ ] Implement authorize/capture flow (manual capture)
- [ ] Implement subscription create/upgrade/downgrade/cancel
- [ ] Build webhook controller with signature verification
- [ ] Handle all critical webhook events (payment success/failure, subscription changes)
- [ ] Build Stripe Elements checkout form (React)
- [ ] Build subscription plans selection UI
- [ ] Implement refund processing
- [ ] Implement capture on check-in trigger
- [ ] Store payment records in database
- [ ] Write webhook idempotency logic
- [ ] Test with Stripe test cards (success, decline, 3DS)
- [ ] Test subscription lifecycle (create, upgrade, cancel)

## Success Criteria

- Booking payment authorizes on checkout, captures on check-in
- Subscription tiers create/upgrade/downgrade correctly
- Webhook handler processes events idempotently
- Stripe Connect splits payments correctly (platform fee + hostel payout)
- Refunds process correctly based on cancellation policy
- All test card scenarios work (success, decline, 3DS, insufficient funds)
- Zero card data stored on platform servers

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Webhook delivery failure | Medium | High | Idempotent handlers; Stripe retries; manual reconciliation job |
| Stripe Connect KYC delays | Medium | Medium | Queue payouts; manual payout option for early tenants |
| VND currency edge cases | Low | Medium | Test with VND amounts; no decimal handling needed |
| Capture fails after authorization expires | Low | High | 7-day capture window; alert if check-in > 7 days after booking |

## Security Considerations

- Stripe webhook signature verification on every event (prevents spoofed webhooks)
- Raw body parsing required for webhook signature (NestJS configuration)
- Stripe secret keys in AWS Secrets Manager; never in code
- PCI-DSS: zero card data touches platform servers; Stripe Elements iframe
- Stripe Connect: Express accounts reduce platform liability
- Payment metadata links to booking/tenant for audit trail

## Next Steps

- Phase 09: Customer Dashboard (payment history, receipts)
- Phase 10: Hostel Dashboard (payout history, revenue reports)
