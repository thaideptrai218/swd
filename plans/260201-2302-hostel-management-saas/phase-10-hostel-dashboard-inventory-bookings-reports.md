---
phase: 10
title: "Hostel Dashboard - Inventory, Bookings, Reports"
status: pending
priority: P2
effort: 28h
dependencies: [5, 7, 8]
blocks: [13]
---

# Phase 10: Hostel Dashboard - Inventory, Bookings, Reports

## Context Links

- [Hostel Booking PMS Research](../reports/researcher-260201-2254-hostel-booking-pms-research.md) - PMS features, host dashboard
- [Phase 05](phase-05-property-inventory-hostels-rooms-beds-amenities.md) - Property/Room/Bed management
- [Phase 07](phase-07-booking-engine-availability-reservations-calendar.md) - Calendar, booking management
- [Phase 08](phase-08-payment-integration-stripe-subscriptions-booking-payments.md) - Revenue, payouts

## Overview

**Priority:** P2 - High
**Status:** Pending
**Description:** Build the hostel management dashboard for HOSTEL_ADMIN and HOSTEL_STAFF roles. Core features: property/room/bed management, availability calendar, booking management (check-in/out, modifications), revenue reports, guest management, and settings. Multi-property navigation for hostel chains.

## Key Insights

- 91% of hoteliers report PMS drives revenue growth (research)
- 89% time savings: 2-10h/week from proper PMS tooling
- Calendar view is primary daily tool for front desk staff
- Multi-property switcher needed for hostel chain tenants
- Real-time updates via SSE for new bookings, check-ins
- Reports: occupancy rate, revenue, ADR (average daily rate) are key metrics

## Requirements

### Functional
- **Overview dashboard:** Today's arrivals, departures, occupancy rate, revenue summary
- **Property management:** CRUD properties, rooms, beds, amenities, images
- **Calendar:** Visual availability grid, drag-to-book, click to view booking
- **Booking management:** List/search bookings, check-in/out, modify, cancel, walk-in
- **Guest management:** Guest list, guest profiles, communication history
- **Reports:** Occupancy rate, revenue (daily/weekly/monthly), ADR, booking sources
- **Staff management:** Invite staff, assign roles, manage permissions
- **Settings:** Property details, check-in/out times, cancellation policies, notification prefs
- **Multi-property switcher:** Dropdown to switch between properties (for chains)

### Non-Functional
- Dashboard loads < 2s
- Calendar renders < 500ms (30-day view)
- Reports generate < 3s
- Real-time: new bookings appear within 5s via SSE

## Architecture

### Dashboard Page Structure

```
apps/web/src/app/(dashboard)/
├── layout.tsx                    # Sidebar + top bar + property switcher
├── page.tsx                      # Overview (today's stats)
├── properties/
│   ├── page.tsx                  # Property list
│   ├── [id]/edit/page.tsx        # Edit property
│   └── new/page.tsx              # Create property
├── rooms/page.tsx                # Room + bed management
├── calendar/page.tsx             # Availability calendar
├── bookings/
│   ├── page.tsx                  # Booking list
│   ├── [id]/page.tsx             # Booking detail
│   └── walk-in/page.tsx          # Walk-in booking form
├── guests/page.tsx               # Guest list
├── reports/
│   ├── page.tsx                  # Reports overview
│   ├── occupancy/page.tsx        # Occupancy report
│   └── revenue/page.tsx          # Revenue report
├── staff/page.tsx                # Staff management
└── settings/
    ├── page.tsx                  # General settings
    ├── payments/page.tsx         # Stripe Connect, payouts
    └── notifications/page.tsx    # Notification preferences
```

### Dashboard Layout

```
┌──────────────────────────────────────────┐
│ [Logo]  Property Switcher ▼   [User] ▼  │
├──────┬───────────────────────────────────┤
│      │                                   │
│  Nav │   Main Content Area               │
│      │                                   │
│  📊  │   Dashboard / Calendar / etc.     │
│  🏠  │                                   │
│  📅  │                                   │
│  📋  │                                   │
│  👥  │                                   │
│  📈  │                                   │
│  ⚙️  │                                   │
│      │                                   │
└──────┴───────────────────────────────────┘
```

## Related Code Files

### Create
- `apps/web/src/app/(dashboard)/layout.tsx` - Dashboard layout (sidebar + topbar)
- `apps/web/src/app/(dashboard)/page.tsx` - Overview dashboard
- `apps/web/src/app/(dashboard)/calendar/page.tsx` - Calendar view
- `apps/web/src/app/(dashboard)/bookings/page.tsx` - Booking list
- `apps/web/src/app/(dashboard)/bookings/[id]/page.tsx` - Booking detail
- `apps/web/src/app/(dashboard)/rooms/page.tsx` - Room/bed management
- `apps/web/src/app/(dashboard)/reports/occupancy/page.tsx` - Occupancy report
- `apps/web/src/app/(dashboard)/reports/revenue/page.tsx` - Revenue report
- `apps/web/src/app/(dashboard)/staff/page.tsx` - Staff management
- `apps/web/src/app/(dashboard)/settings/page.tsx` - Settings
- `apps/web/src/components/dashboard/sidebar-navigation.tsx`
- `apps/web/src/components/dashboard/property-switcher.tsx`
- `apps/web/src/components/dashboard/stats-card.tsx`
- `apps/web/src/components/dashboard/data-table.tsx` - Reusable data table
- `apps/web/src/components/dashboard/chart-wrapper.tsx` - Chart component
- `apps/api/src/modules/report/report.module.ts`
- `apps/api/src/modules/report/report.service.ts`
- `apps/api/src/modules/report/report.controller.ts`

### Modify
- `apps/web/src/middleware.ts` - Dashboard route protection (HOSTEL_ADMIN, HOSTEL_STAFF)
- `apps/api/src/app.module.ts` - Import ReportModule

## Implementation Steps

1. **Build dashboard layout**
   - Collapsible sidebar with navigation links (icons + labels)
   - Top bar: property switcher dropdown, user menu, notifications bell
   - Breadcrumbs for nested navigation
   - Responsive: sidebar becomes bottom tab bar on mobile

2. **Build overview dashboard**
   - Stats cards: today's arrivals, departures, occupancy %, revenue today
   - Upcoming check-ins table (next 24h)
   - Recent bookings activity feed
   - Quick actions: walk-in booking, mark check-in/out

3. **Build calendar page**
   - Reuse calendar component from Phase 07
   - Staff view: shows guest names, booking details on hover
   - Actions: click bed -> check-in/out, drag -> create booking
   - Room filter, date range navigation

4. **Build booking management**
   - Searchable data table: booking ID, guest name, dates, status, amount
   - Filters: status, date range, room type
   - Bulk actions: bulk check-in, bulk check-out
   - Detail page: full booking info, guest info, payment status, timeline

5. **Build room/bed management**
   - Tree view: property -> room -> beds
   - Inline edit for bed status, room pricing
   - Drag-and-drop bed reordering
   - Bulk bed status update (maintenance mode)

6. **Build reports**
   - **Occupancy report:** Daily/weekly/monthly occupancy rate chart; breakdown by room type
   - **Revenue report:** Revenue over time; breakdown by property, room type; comparison periods
   - Charts using Recharts or Chart.js (lightweight)
   ```typescript
   // report.service.ts
   async getOccupancyReport(tenantId: string, propertyId: string, dateRange: DateRange) {
     return this.prisma.$queryRaw`
       SELECT date,
         COUNT(CASE WHEN bb.id IS NOT NULL THEN 1 END)::float / COUNT(b.id) as occupancy_rate
       FROM generate_series($1::date, $2::date, '1 day') AS date
       CROSS JOIN beds b
       JOIN rooms r ON r.id = b.room_id AND r.property_id = ${propertyId}
       LEFT JOIN booking_beds bb ON bb.bed_id = b.id
         AND bb.check_in <= date AND bb.check_out > date
       WHERE b.tenant_id = ${tenantId}
       GROUP BY date ORDER BY date;
     `;
   }
   ```

7. **Build staff management**
   - Invite staff via email (creates user with HOSTEL_STAFF role)
   - Assign to specific properties (for multi-property tenants)
   - Role management: HOSTEL_STAFF (limited), HOSTEL_ADMIN (full)
   - Deactivate/remove staff accounts

8. **Implement SSE for real-time updates**
   ```typescript
   @Sse('events')
   dashboardEvents(@CurrentUser() user): Observable<MessageEvent> {
     return this.eventService.getTenantEvents(user.tenantId).pipe(
       map(event => ({ data: JSON.stringify(event) })),
     );
   }
   ```

## Todo List

- [ ] Build dashboard layout (sidebar + topbar + property switcher)
- [ ] Build overview dashboard with stats cards
- [ ] Build calendar page with staff actions
- [ ] Build booking management (list, detail, check-in/out)
- [ ] Build room/bed management (tree view, inline edit)
- [ ] Build occupancy report with chart
- [ ] Build revenue report with chart
- [ ] Build staff management (invite, roles, deactivate)
- [ ] Build settings pages (property, payments, notifications)
- [ ] Implement property switcher state management
- [ ] Implement SSE for real-time booking updates
- [ ] Build walk-in booking form
- [ ] Add bulk check-in/check-out functionality
- [ ] Test multi-property navigation
- [ ] Test HOSTEL_STAFF vs HOSTEL_ADMIN permissions

## Success Criteria

- Dashboard loads < 2s with today's statistics
- Calendar renders 30-day view < 500ms
- Check-in/check-out updates booking status correctly
- Reports display accurate occupancy and revenue data
- Multi-property switcher maintains context across pages
- SSE delivers new booking notifications within 5s
- Staff management: invite, role change, deactivate work correctly

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Complex report queries slow | Medium | Medium | Materialized views; nightly refresh |
| SSE connection drops | Medium | Low | Auto-reconnect with exponential backoff |
| Multi-property state confusion | Medium | Medium | Property context in URL + React context |
| Dashboard data stale | Low | Medium | SSE updates + polling fallback |

## Security Considerations

- Dashboard routes protected by HOSTEL_ADMIN / HOSTEL_STAFF roles
- Staff can only view/manage properties they are assigned to
- Revenue data visible only to HOSTEL_ADMIN
- SSE connections authenticated; tenant-scoped events only
- Audit log captures all staff actions (check-in, price changes, etc.)

## Next Steps

- Phase 13: Admin Panel (super admin view across all tenants)
- Phase 14: Testing (E2E tests for dashboard flows)
