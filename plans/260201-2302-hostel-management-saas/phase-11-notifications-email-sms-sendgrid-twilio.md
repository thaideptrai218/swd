---
phase: 11
title: "Notifications - Email & SMS via SendGrid & Twilio"
status: pending
priority: P2
effort: 16h
dependencies: [7, 8]
blocks: []
---

# Phase 11: Notifications - Email & SMS via SendGrid & Twilio

## Context Links

- [Hostel Booking PMS Research](../reports/researcher-260201-2254-hostel-booking-pms-research.md) - Notification best practices
- [Tech Stack](../../docs/tech-stack.md) - SendGrid, Twilio, OneSignal
- [Phase 07](phase-07-booking-engine-availability-reservations-calendar.md) - Booking events trigger notifications
- [Phase 08](phase-08-payment-integration-stripe-subscriptions-booking-payments.md) - Payment events trigger notifications

## Overview

**Priority:** P2 - High
**Status:** Pending
**Description:** Implement multi-channel notification system: transactional emails (SendGrid), SMS (Twilio), and in-app notifications. Event-driven via SQS queues. Template-based with per-tenant branding. Tier-gated: FREE (email only), PRO (email + SMS), ENTERPRISE (all channels).

## Key Insights

- Notification overload causes user fatigue; limit to essential events
- Pre-arrival reminder (24h before) reduces no-shows
- Template-based: reusable templates with dynamic variables per tenant branding
- SQS queue decouples notification sending from booking/payment flow (no blocking)
- Tier gating: SMS costs money; reserve for PRO+ tiers

## Requirements

### Functional
- **Email notifications:** Booking confirmation, payment receipt, pre-arrival reminder, check-out summary, review prompt, password reset, welcome email
- **SMS notifications:** Booking confirmation, pre-arrival reminder (24h), check-in code
- **In-app notifications:** Bell icon with unread count, notification list, mark as read
- **Hostel staff notifications:** New booking alert, check-in reminder, cancellation alert
- **Template management:** HTML email templates with tenant logo/colors
- **Preferences:** Users can toggle notification channels per event type
- **Scheduling:** Pre-arrival reminders sent 24h before check-in (cron job)

### Non-Functional
- Email delivery < 30s from trigger event
- SMS delivery < 10s from trigger event
- Queue processing: 99.9% delivery rate
- Template rendering < 100ms

## Architecture

### Event-Driven Notification Pipeline

```
Booking/Payment Event
       │
       ├── Emit to EventEmitter (NestJS)
       │
       └── NotificationService
              │
              ├── Check user preferences
              ├── Check tenant tier (feature gate)
              ├── Render template
              └── Push to SQS Queue
                     │
                     ├── Email Worker (Lambda) -> SendGrid API
                     ├── SMS Worker (Lambda) -> Twilio API
                     └── In-App Worker -> Write to notifications table
```

### Notification Events

| Event | Email | SMS | In-App | Recipient |
|-------|-------|-----|--------|-----------|
| Booking confirmed | Yes | Yes (PRO+) | Yes | Customer |
| Payment receipt | Yes | No | Yes | Customer |
| Pre-arrival reminder | Yes | Yes (PRO+) | Yes | Customer |
| Check-out summary | Yes | No | Yes | Customer |
| Review prompt | Yes | No | Yes | Customer |
| New booking alert | Yes | Yes (PRO+) | Yes | Hostel Staff |
| Cancellation alert | Yes | No | Yes | Hostel Staff |
| Subscription payment | Yes | No | No | Hostel Admin |
| Password reset | Yes | No | No | Any user |

## Related Code Files

### Create
- `apps/api/src/modules/notification/notification.module.ts`
- `apps/api/src/modules/notification/notification.service.ts`
- `apps/api/src/modules/notification/notification.controller.ts`
- `apps/api/src/modules/notification/services/email-sender.service.ts`
- `apps/api/src/modules/notification/services/sms-sender.service.ts`
- `apps/api/src/modules/notification/services/in-app-notification.service.ts`
- `apps/api/src/modules/notification/services/template-renderer.service.ts`
- `apps/api/src/modules/notification/dto/notification-preference.dto.ts`
- `apps/api/src/modules/notification/templates/` - Email HTML templates
- `apps/api/src/modules/notification/listeners/booking-notification.listener.ts`
- `apps/api/src/modules/notification/listeners/payment-notification.listener.ts`
- `apps/web/src/components/notification/notification-bell.tsx`
- `apps/web/src/components/notification/notification-dropdown.tsx`
- `packages/shared/src/types/notification-types.ts`
- `packages/shared/src/constants/notification-events.ts`

### Modify
- `apps/api/src/app.module.ts` - Import NotificationModule
- `apps/api/src/modules/booking/booking.service.ts` - Emit booking events
- `apps/api/src/modules/payment/payment.service.ts` - Emit payment events

## Implementation Steps

1. **Create NotificationModule with event listeners**
   ```typescript
   @Injectable()
   export class BookingNotificationListener {
     @OnEvent('booking.confirmed')
     async handleBookingConfirmed(payload: BookingConfirmedEvent) {
       const preferences = await this.notificationService.getUserPreferences(payload.userId);
       if (preferences.email) await this.queueEmail('booking-confirmed', payload);
       if (preferences.sms && this.featureGate.check(payload.tenantId, 'sms'))
         await this.queueSms('booking-confirmed', payload);
       await this.createInAppNotification(payload);
     }
   }
   ```

2. **Implement email sending via SendGrid**
   ```typescript
   @Injectable()
   export class EmailSenderService {
     async sendEmail(to: string, templateId: string, variables: Record<string, any>) {
       await this.sendgrid.send({
         to,
         from: { email: 'noreply@swd.vn', name: variables.tenantName || 'SWD' },
         templateId: SENDGRID_TEMPLATES[templateId],
         dynamicTemplateData: variables,
       });
     }
   }
   ```

3. **Implement SMS via Twilio**
   ```typescript
   @Injectable()
   export class SmsSenderService {
     async sendSms(to: string, message: string) {
       await this.twilio.messages.create({
         body: message,
         from: process.env.TWILIO_PHONE_NUMBER,
         to,
       });
     }
   }
   ```

4. **Create email templates**
   - Booking confirmation: property name, dates, bed details, total price, cancellation policy
   - Payment receipt: amount, payment method, invoice link
   - Pre-arrival: check-in time, address, directions, hostel contact
   - Review prompt: property name, "Rate your stay" CTA
   - All templates include tenant logo + brand colors

5. **Implement SQS queue integration**
   ```typescript
   async queueNotification(type: string, channel: 'email' | 'sms', payload: any) {
     await this.sqs.sendMessage({
       QueueUrl: NOTIFICATION_QUEUE_URL,
       MessageBody: JSON.stringify({ type, channel, payload }),
       MessageGroupId: payload.tenantId, // FIFO ordering per tenant
     });
   }
   ```

6. **Implement in-app notifications**
   - Store in notifications table (tenant-scoped)
   - API: GET /notifications (paginated), PATCH /notifications/:id/read
   - Frontend: bell icon with unread count badge, dropdown list
   - SSE for real-time notification delivery

7. **Implement scheduled notifications (cron)**
   ```typescript
   @Cron('0 * * * *') // every hour
   async sendPreArrivalReminders() {
     const bookings = await this.bookingService.findCheckingInWithin(24, 25); // 24-25h from now
     for (const booking of bookings) {
       await this.queueNotification('pre-arrival', 'email', booking);
     }
   }
   ```

8. **User notification preferences**
   - Settings page: toggle per event type per channel
   - Stored in user_notification_preferences table
   - Default: all email on; SMS off (opt-in)

## Todo List

- [ ] Create NotificationModule with event listeners
- [ ] Implement SendGrid email service
- [ ] Implement Twilio SMS service
- [ ] Create HTML email templates (booking, payment, reminder, review)
- [ ] Implement SQS queue for async notification delivery
- [ ] Build in-app notification system (DB + API)
- [ ] Build notification bell UI component
- [ ] Implement user notification preferences
- [ ] Implement scheduled pre-arrival reminders (cron)
- [ ] Implement tier-based feature gating (SMS for PRO+)
- [ ] Add tenant branding to email templates
- [ ] Write notification delivery tests
- [ ] Test email rendering across email clients (Gmail, Outlook)

## Success Criteria

- Booking confirmation email sent < 30s after booking
- SMS delivered < 10s for PRO+ tenants
- In-app notification appears in real-time via SSE
- Pre-arrival reminders sent 24h before check-in
- User preferences correctly gate notification channels
- Tier gating blocks SMS for FREE tier
- Email templates render correctly with tenant branding

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| SendGrid deliverability issues | Low | High | Domain verification; SPF/DKIM/DMARC; warm-up IP |
| Twilio SMS cost overruns | Medium | Medium | Tier gating; daily SMS budget per tenant |
| SQS message loss | Low | High | DLQ (dead letter queue); retry 3x; alert on DLQ depth |
| Email template rendering inconsistency | Medium | Low | Test with Litmus/Email on Acid; stick to basic HTML |

## Security Considerations

- SendGrid API key + Twilio credentials in AWS Secrets Manager
- Unsubscribe link in all marketing emails (CAN-SPAM compliance)
- SMS opt-in consent stored; withdrawal option available
- Notification content avoids sensitive data (no passport numbers, payment details in SMS)
- Rate limit: max 10 notifications per user per hour

## Next Steps

- Phase 14: Testing (notification delivery tests)
