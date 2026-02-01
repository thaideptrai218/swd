---
phase: 9
title: "Customer Dashboard - Search, Book, Reviews"
status: pending
priority: P2
effort: 28h
dependencies: [6, 7, 8]
blocks: [12]
---

# Phase 09: Customer Dashboard - Search, Book, Reviews

## Context Links

- [Hostel Booking PMS Research](../reports/researcher-260201-2254-hostel-booking-pms-research.md) - UX best practices, checkout flow
- [Phase 06](phase-06-search-filtering-postgresql-fts-postgis.md) - Search UI components
- [Phase 07](phase-07-booking-engine-availability-reservations-calendar.md) - Booking checkout
- [Phase 08](phase-08-payment-integration-stripe-subscriptions-booking-payments.md) - Payment UI

## Overview

**Priority:** P2 - High
**Status:** Pending
**Description:** Build the customer-facing web application: homepage, hostel search/filter, property detail pages, booking flow, user profile, booking history, and review submission. Mobile-first responsive design using Next.js App Router + Tailwind + shadcn/ui.

## Key Insights

- 60%+ traffic is mobile; mobile-first responsive design non-negotiable
- Booking abandonment drops 40% when preferred payment method is unavailable
- Verified-purchase-only reviews build trust (Hostelworld model)
- Server Components for search results pages (SEO + performance)
- Client Components only where interactivity needed (date picker, payment form)

## Requirements

### Functional
- Homepage: hero search bar, featured hostels, popular destinations
- Search results page: list + map toggle, filters sidebar, sort options
- Property detail page: photos gallery, description, amenities, room/bed types, pricing, reviews, map
- Booking flow: date + bed selection -> guest info -> payment -> confirmation
- User profile: edit personal info, change password, notification preferences
- Booking history: upcoming + past bookings, booking details, cancel/modify
- Review submission: post-checkout prompt, star rating + text, category breakdowns
- Favorites: save/unsave properties, view favorites list

### Non-Functional
- First Contentful Paint < 1.5s
- Lighthouse score > 90 (performance, accessibility, SEO)
- Mobile responsive from 320px to 2560px
- SSR/SSG for search + property pages (SEO)
- Client-side for interactive components only

## Architecture

### Page Structure (Next.js App Router)

```
apps/web/src/app/
├── (marketing)/
│   ├── page.tsx                      # Homepage
│   └── about/page.tsx
├── (customer)/
│   ├── search/page.tsx               # Search results (SSR)
│   ├── property/[slug]/
│   │   ├── page.tsx                  # Property detail (SSR)
│   │   └── book/page.tsx             # Booking checkout
│   ├── booking/
│   │   ├── [id]/page.tsx             # Booking detail
│   │   └── confirmation/page.tsx     # Post-payment confirmation
│   ├── profile/page.tsx              # User profile
│   ├── bookings/page.tsx             # Booking history
│   ├── favorites/page.tsx            # Saved properties
│   └── reviews/[bookingId]/page.tsx  # Write review
├── (auth)/
│   ├── login/page.tsx
│   ├── register/page.tsx
│   └── forgot-password/page.tsx
└── layout.tsx                        # Root layout (nav, footer)
```

### Component Architecture

```
Layout (Server)
├── Navbar (Client - auth state, mobile menu)
├── Page Content (Server - data fetching)
│   ├── SearchBar (Client - interactive inputs)
│   ├── PropertyCard (Server - static content)
│   ├── FilterSidebar (Client - interactive filters)
│   ├── DatePicker (Client - calendar widget)
│   ├── StripeCheckout (Client - payment form)
│   └── ReviewForm (Client - star input, text)
└── Footer (Server - static links)
```

## Related Code Files

### Create
- `apps/web/src/app/(marketing)/page.tsx` - Homepage
- `apps/web/src/app/(customer)/search/page.tsx` - Search results
- `apps/web/src/app/(customer)/property/[slug]/page.tsx` - Property detail
- `apps/web/src/app/(customer)/property/[slug]/book/page.tsx` - Booking checkout
- `apps/web/src/app/(customer)/booking/[id]/page.tsx` - Booking detail
- `apps/web/src/app/(customer)/bookings/page.tsx` - Booking history
- `apps/web/src/app/(customer)/profile/page.tsx` - User profile
- `apps/web/src/app/(customer)/favorites/page.tsx` - Saved properties
- `apps/web/src/app/(auth)/login/page.tsx` - Login
- `apps/web/src/app/(auth)/register/page.tsx` - Register
- `apps/web/src/components/layout/navbar.tsx`
- `apps/web/src/components/layout/footer.tsx`
- `apps/web/src/components/property/photo-gallery.tsx`
- `apps/web/src/components/property/amenity-list.tsx`
- `apps/web/src/components/property/room-type-card.tsx`
- `apps/web/src/components/property/review-summary.tsx`
- `apps/web/src/components/booking/booking-card.tsx`
- `apps/web/src/lib/api-client.ts` - API fetch wrapper

### Modify
- `apps/web/src/app/layout.tsx` - Root layout
- `apps/web/src/middleware.ts` - Route protection rules

## Implementation Steps

1. **Build root layout + navigation**
   - Responsive navbar: logo, search shortcut, login/register (or user menu)
   - Mobile hamburger menu with slide-out drawer
   - Footer: links, language switcher, social media

2. **Build homepage**
   - Hero: full-width search bar (location, dates, guests)
   - Featured hostels carousel (Server Component, fetch top-rated)
   - Popular destinations grid (Vietnam cities with hostel count)
   - "How it works" section (3 steps: Search, Book, Stay)

3. **Build search results page**
   - Server Component fetches initial results (SSR for SEO)
   - Client filter sidebar with URL state sync (searchParams)
   - Property cards: image, name, price, rating, distance, available beds
   - Toggle between list and map view
   - Infinite scroll with cursor pagination

4. **Build property detail page**
   - Photo gallery (swipeable on mobile)
   - Property info: description, amenities, check-in/out times, policies
   - Room types with bed availability for selected dates
   - Price breakdown per night
   - Reviews section with rating summary + individual reviews
   - Map with hostel location + nearby landmarks
   - "Book Now" CTA button (sticky on mobile)

5. **Build booking checkout flow**
   - Step 1: Review selection (dates, beds, pricing)
   - Step 2: Guest information form (React Hook Form + Zod)
   - Step 3: Payment via Stripe Elements
   - Step 4: Confirmation with booking details + receipt

6. **Build booking history page**
   - Tabs: upcoming / past / cancelled
   - Booking cards with status badge, property info, dates
   - Actions: view details, modify, cancel, write review
   - Pagination

7. **Build user profile**
   - Edit: name, email, phone, nationality
   - Change password
   - Notification preferences (email, SMS toggles)
   - Connected accounts (Google OAuth)
   - Delete account (GDPR)

8. **Build favorites functionality**
   - Heart icon on property cards (toggle)
   - Favorites page: grid of saved properties
   - Stored in DB (user_favorites table) with Redis cache

## Todo List

- [ ] Build root layout with responsive navbar + footer
- [ ] Build homepage (hero, featured, destinations)
- [ ] Build search results page with filter sidebar
- [ ] Build property detail page with photo gallery
- [ ] Build booking checkout flow (4 steps)
- [ ] Build booking confirmation page
- [ ] Build booking history page (upcoming/past/cancelled)
- [ ] Build booking detail page
- [ ] Build user profile page
- [ ] Build favorites page + toggle functionality
- [ ] Build login/register/forgot-password pages
- [ ] Implement API client wrapper with auth headers
- [ ] Add SEO metadata (title, description, Open Graph)
- [ ] Test responsive design on mobile/tablet/desktop
- [ ] Lighthouse audit: target > 90

## Success Criteria

- All customer pages render correctly on mobile (320px) and desktop (1440px)
- Search -> Property -> Book flow completes end-to-end
- Booking history shows correct status for all booking states
- User can modify/cancel bookings from dashboard
- Lighthouse performance score > 90
- SSR pages have proper SEO metadata
- Auth flow works: register -> login -> protected pages

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| SSR hydration mismatch | Medium | Medium | Server/Client component boundary discipline |
| Mobile UX regressions | Medium | High | Test on real devices; BrowserStack |
| Slow property page (many images) | Medium | Medium | Lazy loading; blurred placeholders; WebP format |
| SEO indexing issues | Low | High | Proper meta tags; sitemap.xml; structured data |

## Security Considerations

- CSRF protection via NextAuth.js tokens
- XSS prevention: React auto-escapes; CSP headers
- Sensitive pages (profile, bookings) behind auth middleware
- Rate limit on login/register endpoints
- User data deletion (GDPR) removes PII; retains anonymized booking records

## Next Steps

- Phase 12: Reviews & Ratings (review submission UI from booking history)
- Phase 14: Testing (E2E tests for customer flows)
