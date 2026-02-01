---
phase: 7
title: "Booking Engine - Availability, Reservations, Calendar"
status: pending
priority: P1
effort: 32h
dependencies: [5, 6]
blocks: [8, 9, 10, 11, 12]
---

# Phase 07: Booking Engine - Availability, Reservations, Calendar

## Context Links

- [Hostel Booking PMS Research](../reports/researcher-260201-2254-hostel-booking-pms-research.md) - Checkout flow, payment integration
- [Phase 05](phase-05-property-inventory-hostels-rooms-beds-amenities.md) - Bed-level inventory
- [Phase 06](phase-06-search-filtering-postgresql-fts-postgis.md) - Availability check logic

## Overview

**Priority:** P1 - Critical Path (highest effort phase)
**Status:** Pending
**Description:** Implement the core booking engine: real-time availability calendar, bed-level reservation flow, booking lifecycle (PENDING -> CONFIRMED -> CHECKED_IN -> CHECKED_OUT), concurrency handling via optimistic locking, and cancellation policies.

## Key Insights

- Bed-level booking prevents dorm overbooking (critical from PMS research)
- Optimistic locking on bed reservation prevents double-booking race conditions
- Booking hold: 15-min temporary reservation during checkout to prevent conflicts
- Cancellation policy per property: flexible (24h free), moderate (48h), strict (no refund)
- Calendar view is essential for hostel staff to manage daily operations
- Pre-authorization recommended for payment holds (capture on check-in)

## Requirements

### Functional
- Availability calendar: visual grid showing bed status per day per room
- Booking flow: select property -> select room/bed -> enter guest info -> payment -> confirmation
- Booking hold: 15-min temporary lock on selected beds during checkout
- Booking statuses: PENDING, CONFIRMED, CHECKED_IN, CHECKED_OUT, CANCELLED, NO_SHOW
- Guest information: name, email, phone, nationality, passport (optional)
- Cancellation: automated refund based on property cancellation policy
- Modification: change dates (subject to availability), add/remove beds
- Group booking: multiple beds in single transaction
- Walk-in booking: staff creates booking on behalf of walk-in guest

### Non-Functional
- Booking creation < 3s end-to-end
- Zero double-bookings (concurrency-safe)
- Calendar renders < 500ms for 30-day view
- Support 100 concurrent booking attempts per property

## Architecture

### Booking Flow State Machine

```
                    ┌──── CANCELLED
                    │
PENDING ──── CONFIRMED ──── CHECKED_IN ──── CHECKED_OUT
   │              │                              │
   └── EXPIRED    └──── NO_SHOW                  └── (complete)
   (15min hold)   (auto after check-in time)
```

### Concurrency Control

```
1. Customer selects beds + dates
2. API creates booking_hold (Redis key: hold:{bed_id}:{date}, TTL: 15min)
3. Customer completes checkout
4. API transaction:
   a. Verify hold still exists (not expired)
   b. Check bed availability (DB query with FOR UPDATE)
   c. Create booking + booking_beds records
   d. Delete hold keys
   e. Trigger payment authorization
5. If conflict: return 409 Conflict with alternative suggestions
```

### Calendar Data Structure

```typescript
// Calendar API response
interface CalendarDay {
  date: string; // ISO date
  rooms: {
    roomId: string;
    roomName: string;
    beds: {
      bedId: string;
      bedLabel: string;
      status: 'available' | 'booked' | 'checked_in' | 'maintenance';
      bookingId?: string;
      guestName?: string;
    }[];
  }[];
}
```

## Related Code Files

### Create
- `apps/api/src/modules/booking/booking.module.ts`
- `apps/api/src/modules/booking/booking.controller.ts`
- `apps/api/src/modules/booking/booking.service.ts`
- `apps/api/src/modules/booking/services/availability.service.ts`
- `apps/api/src/modules/booking/services/booking-hold.service.ts`
- `apps/api/src/modules/booking/services/cancellation.service.ts`
- `apps/api/src/modules/booking/dto/create-booking.dto.ts`
- `apps/api/src/modules/booking/dto/modify-booking.dto.ts`
- `apps/api/src/modules/booking/dto/calendar-query.dto.ts`
- `apps/api/src/modules/booking/guards/booking-owner.guard.ts`
- `apps/web/src/app/(customer)/property/[slug]/book/page.tsx`
- `apps/web/src/components/booking/date-picker.tsx`
- `apps/web/src/components/booking/bed-selector.tsx`
- `apps/web/src/components/booking/guest-form.tsx`
- `apps/web/src/components/booking/checkout-summary.tsx`
- `apps/web/src/components/calendar/availability-calendar.tsx`
- `packages/shared/src/types/booking-types.ts`

### Modify
- `apps/api/src/app.module.ts` - Import BookingModule

## Implementation Steps

1. **Implement AvailabilityService**
   ```typescript
   @Injectable()
   export class AvailabilityService {
     async getAvailability(propertyId: string, checkIn: Date, checkOut: Date) {
       // Query beds with booking overlap check
       // Return per-room bed availability
     }

     async getCalendar(propertyId: string, startDate: Date, endDate: Date) {
       // Generate day-by-day bed status grid
       // Include booking details for staff view
     }
   }
   ```

2. **Implement BookingHoldService (Redis)**
   ```typescript
   @Injectable()
   export class BookingHoldService {
     async createHold(bedIds: string[], dates: DateRange, userId: string): Promise<string> {
       const holdId = uuid();
       const multi = this.redis.multi();
       for (const bedId of bedIds) {
         for (const date of eachDay(dates)) {
           const key = `hold:${bedId}:${date}`;
           multi.set(key, holdId, 'EX', 900); // 15 min TTL
         }
       }
       await multi.exec();
       return holdId;
     }

     async verifyHold(holdId: string, bedIds: string[], dates: DateRange): Promise<boolean> {
       // Verify all hold keys still belong to this holdId
     }

     async releaseHold(holdId: string) {
       // Delete all keys matching this holdId
     }
   }
   ```

3. **Implement BookingService**
   ```typescript
   @Injectable()
   export class BookingService {
     @Transaction()
     async createBooking(dto: CreateBookingDto, userId: string) {
       // 1. Verify hold
       // 2. Lock beds (SELECT ... FOR UPDATE)
       // 3. Double-check availability
       // 4. Calculate total price
       // 5. Create booking + booking_beds + booking_guests
       // 6. Release hold
       // 7. Return booking with payment intent
     }
   }
   ```

4. **Implement cancellation logic**
   ```typescript
   async cancelBooking(bookingId: string, userId: string) {
     const booking = await this.findOne(bookingId);
     const policy = booking.property.cancellationPolicy;
     const hoursUntilCheckIn = differenceInHours(booking.checkIn, new Date());

     let refundPercentage = 0;
     if (policy === 'FLEXIBLE' && hoursUntilCheckIn >= 24) refundPercentage = 100;
     else if (policy === 'MODERATE' && hoursUntilCheckIn >= 48) refundPercentage = 100;
     else if (policy === 'MODERATE' && hoursUntilCheckIn >= 24) refundPercentage = 50;
     // STRICT: no refund

     // Process refund via Stripe
     // Update booking status to CANCELLED
   }
   ```

5. **Build booking checkout UI**
   - Step 1: Date selection + bed/room picker
   - Step 2: Guest information form
   - Step 3: Payment (Stripe Elements)
   - Step 4: Confirmation page
   - 15-min countdown timer visible during checkout

6. **Build availability calendar component**
   - Grid: rows = beds, columns = dates
   - Color-coded: green (available), blue (booked), orange (checked-in), red (maintenance)
   - Click on cell to view booking details (staff) or start booking (customer)
   - Drag to select date range for new booking

7. **Implement auto-expiry for pending bookings**
   - Cron job (NestJS @Cron) runs every 5 minutes
   - Expire bookings stuck in PENDING > 15 min
   - Mark as NO_SHOW if not checked in by check-in time + 24h

8. **Walk-in booking endpoint**
   - HOSTEL_STAFF can create booking without payment (pay at desk)
   - Immediately set status to CHECKED_IN
   - Record payment method as CASH

## Todo List

- [ ] Implement AvailabilityService (per-bed, per-day)
- [ ] Implement BookingHoldService with Redis TTL
- [ ] Implement BookingService with optimistic locking
- [ ] Implement CancellationService with policy-based refunds
- [ ] Build booking checkout UI (4 steps)
- [ ] Build availability calendar grid component
- [ ] Implement booking modification (date change, add/remove beds)
- [ ] Implement group booking (multiple beds)
- [ ] Implement walk-in booking for staff
- [ ] Add auto-expiry cron for pending bookings
- [ ] Add auto-no-show cron for missed check-ins
- [ ] Write concurrency tests (parallel booking attempts)
- [ ] Write booking lifecycle tests (all status transitions)
- [ ] Performance test: 100 concurrent booking attempts

## Success Criteria

- Zero double-bookings under concurrent load (verified by test)
- 15-min hold prevents conflicts during checkout
- Booking lifecycle state transitions are valid (no invalid jumps)
- Cancellation refunds calculated correctly per policy
- Calendar renders 30-day view < 500ms
- Walk-in booking works for staff role
- Auto-expiry cleans up stale pending bookings

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Double booking race condition | High | Critical | Optimistic locking + Redis holds + DB FOR UPDATE |
| Hold expiry during slow checkout | Medium | High | 15-min TTL; extend option; clear UX countdown |
| Calendar query slow for large properties | Medium | Medium | Materialized view; date-range partitioning |
| Timezone handling errors | Medium | High | Store all dates in UTC; convert in presentation layer |

## Security Considerations

- Booking hold tied to authenticated user; cannot be hijacked
- Guest passport data encrypted at rest (per-tenant key)
- Payment authorization only; capture deferred to check-in (reduces fraud)
- Booking modification requires owner or HOSTEL_ADMIN role
- Rate limit: 10 booking attempts per user per hour

## Next Steps

- Phase 08: Payment Integration (Stripe payment flow for bookings)
- Phase 09: Customer Dashboard (booking history, active bookings)
- Phase 10: Hostel Dashboard (calendar view, booking management)
