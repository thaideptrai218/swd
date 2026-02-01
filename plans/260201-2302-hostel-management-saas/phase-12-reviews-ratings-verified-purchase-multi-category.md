---
phase: 12
title: "Reviews & Ratings - Verified Purchase, Multi-Category"
status: pending
priority: P2
effort: 16h
dependencies: [7, 9]
blocks: []
---

# Phase 12: Reviews & Ratings - Verified Purchase, Multi-Category

## Context Links

- [Hostel Booking PMS Research](../reports/researcher-260201-2254-hostel-booking-pms-research.md) - Review trust, category breakdowns
- [Phase 07](phase-07-booking-engine-availability-reservations-calendar.md) - Booking links to reviews
- [Phase 09](phase-09-customer-dashboard-search-book-reviews.md) - Review submission UI

## Overview

**Priority:** P2 - Medium
**Status:** Pending
**Description:** Implement verified-purchase-only review system with multi-category star ratings (Hostelworld-style). Categories: cleanliness, staff, atmosphere, location, security, character. Overall rating computed as average. Moderation queue for hostel admins. Reviews linked to specific bookings.

## Key Insights

- 13M reviews on Hostelworld; social proof drives conversions (research)
- Verified-purchase-only prevents fake reviews (only post-checkout guests can review)
- Multi-category ratings provide actionable feedback for hostel operators
- Properties visible on search from approval; top listings need 10+ reviews
- Review window: 30 days after check-out (prevent stale reviews)
- One review per booking (prevent spam)

## Requirements

### Functional
- Review submission: only after check-out, within 30-day window
- Star ratings: 1-5 per category (cleanliness, staff, atmosphere, location, security, character)
- Overall rating: computed average of category ratings
- Text review: 50-2000 characters, optional
- Review display: on property page, sorted by recent; filterable by rating
- Property aggregate: average overall rating, review count, category averages
- Review prompt: email/in-app notification 24h after check-out
- Moderation: hostel admin can report/flag reviews; super admin can hide/remove
- Response: hostel admin can reply to reviews (public)

### Non-Functional
- One review per booking (enforced at DB level)
- Review aggregation cached in Redis (update on new review)
- Property rating recalculated async (not blocking review submission)

## Architecture

### Data Model

```
Review
├── id, tenant_id, property_id, user_id, booking_id (unique constraint)
├── overall_rating (computed: avg of categories)
├── category_ratings: { cleanliness, staff, atmosphere, location, security, character }
├── text (optional, 50-2000 chars)
├── status: PUBLISHED | HIDDEN | FLAGGED
├── created_at
└── ReviewResponse (one-to-one)
    ├── id, review_id, user_id (hostel admin)
    ├── text
    └── created_at

PropertyRatingAggregate (materialized/cached)
├── property_id
├── overall_average, review_count
├── category_averages: { cleanliness, staff, ... }
└── rating_distribution: { 1: count, 2: count, ... 5: count }
```

### Review Submission Flow

```
Check-out completed
    │
    ├── (24h later) Review prompt notification
    │
    └── Customer visits review page
         │
         ├── Verify: booking exists, status = CHECKED_OUT, within 30 days
         ├── Verify: no existing review for this booking
         ├── Submit category ratings + text
         ├── Compute overall rating
         ├── Save review (status: PUBLISHED)
         └── Async: recalculate property aggregate
```

## Related Code Files

### Create
- `apps/api/src/modules/review/review.module.ts`
- `apps/api/src/modules/review/review.controller.ts`
- `apps/api/src/modules/review/review.service.ts`
- `apps/api/src/modules/review/dto/create-review.dto.ts`
- `apps/api/src/modules/review/dto/review-response.dto.ts`
- `apps/api/src/modules/review/services/rating-aggregation.service.ts`
- `apps/web/src/app/(customer)/reviews/[bookingId]/page.tsx` - Write review
- `apps/web/src/components/review/star-input.tsx` - Interactive star rating
- `apps/web/src/components/review/category-rating-input.tsx`
- `apps/web/src/components/review/review-card.tsx`
- `apps/web/src/components/review/rating-summary.tsx` - Aggregate display
- `packages/shared/src/types/review-types.ts`
- `packages/shared/src/constants/review-categories.ts`

### Modify
- `apps/api/src/app.module.ts` - Import ReviewModule
- `apps/web/src/app/(customer)/property/[slug]/page.tsx` - Display reviews section
- `apps/api/src/modules/search/search.service.ts` - Include rating in search results

## Implementation Steps

1. **Create ReviewModule**
   ```typescript
   @Controller('reviews')
   export class ReviewController {
     @Post()
     @Roles(UserRole.CUSTOMER)
     async createReview(@Body() dto: CreateReviewDto, @CurrentUser() user) {
       // Verify booking ownership + status + time window
       return this.reviewService.create(dto, user);
     }

     @Get('property/:propertyId')
     async getPropertyReviews(@Param('propertyId') id, @Query() pagination) {
       return this.reviewService.findByProperty(id, pagination);
     }
   }
   ```

2. **Implement review validation**
   - Booking must exist and belong to user
   - Booking status must be CHECKED_OUT
   - Check-out date must be within last 30 days
   - No existing review for this booking (unique constraint)
   - Category ratings: all 6 required, each 1-5
   - Text: optional, 50-2000 chars if provided

3. **Implement rating aggregation**
   ```typescript
   @Injectable()
   export class RatingAggregationService {
     async recalculate(propertyId: string) {
       const result = await this.prisma.$queryRaw`
         SELECT
           AVG(overall_rating) as overall_average,
           COUNT(*) as review_count,
           AVG((category_ratings->>'cleanliness')::float) as avg_cleanliness,
           AVG((category_ratings->>'staff')::float) as avg_staff,
           -- ... other categories
           jsonb_build_object(
             '1', COUNT(*) FILTER (WHERE overall_rating >= 1 AND overall_rating < 2),
             '2', COUNT(*) FILTER (WHERE overall_rating >= 2 AND overall_rating < 3),
             '3', COUNT(*) FILTER (WHERE overall_rating >= 3 AND overall_rating < 4),
             '4', COUNT(*) FILTER (WHERE overall_rating >= 4 AND overall_rating < 5),
             '5', COUNT(*) FILTER (WHERE overall_rating = 5)
           ) as distribution
         FROM reviews WHERE property_id = ${propertyId} AND status = 'PUBLISHED';
       `;
       // Cache in Redis with property key
       await this.redis.set(`rating:${propertyId}`, JSON.stringify(result), 'EX', 3600);
     }
   }
   ```

4. **Build review submission UI**
   - Star input component (clickable/tappable stars)
   - 6 category rows with labels + star inputs
   - Text area with character count
   - Preview before submit
   - Success confirmation with "View your review" link

5. **Build review display on property page**
   - Rating summary card: overall score, star distribution bar chart, category averages
   - Review list: user name, date, star rating, text, hostel response
   - Sort: most recent, highest rated, lowest rated
   - Pagination (load more)

6. **Implement hostel admin review response**
   - One response per review
   - Displayed publicly below the review
   - Notification to customer when hostel responds

7. **Implement moderation**
   - Flag button on reviews (for hostel admins)
   - Super admin review queue: flagged reviews for manual review
   - Actions: keep published, hide, remove
   - Reason tracking for moderation actions

## Todo List

- [ ] Create ReviewModule (controller, service, DTOs)
- [ ] Implement review validation (booking ownership, time window, uniqueness)
- [ ] Implement rating aggregation service with Redis caching
- [ ] Build star input component
- [ ] Build category rating input form
- [ ] Build review submission page
- [ ] Build review display section on property page
- [ ] Build rating summary card component
- [ ] Implement hostel admin review response
- [ ] Implement review moderation (flag, hide, remove)
- [ ] Integrate review prompt in notification system (Phase 11)
- [ ] Update search results to include rating data
- [ ] Write review creation tests (validation, aggregation)

## Success Criteria

- Only checked-out guests can submit reviews (within 30 days)
- One review per booking enforced
- Category ratings correctly compute overall average
- Property aggregate updates after new review
- Review displays correctly on property page with sort/pagination
- Hostel admin can respond to reviews
- Moderation flow works for flagged reviews

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Fake review attempts | Low | High | Verified-purchase-only; one per booking |
| Rating manipulation by hostel | Low | High | Cannot delete reviews; only flag for moderation |
| Aggregate cache stale | Low | Low | Recalculate on new review; 1h TTL fallback |
| Offensive review content | Medium | Medium | Text moderation; flag system; admin queue |

## Security Considerations

- Reviews linked to verified bookings (cannot fabricate)
- Review text sanitized (XSS prevention)
- Hostel admins cannot delete/edit customer reviews
- Super admin moderation actions logged in audit trail
- Rate limit: 5 reviews per user per day

## Next Steps

- Phase 14: Testing (review flow E2E tests)
