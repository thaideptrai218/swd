---
phase: 6
title: "Search & Filtering - PostgreSQL FTS + PostGIS"
status: pending
priority: P1
effort: 24h
dependencies: [5]
blocks: [7, 9]
---

# Phase 06: Search & Filtering - PostgreSQL FTS + PostGIS

## Context Links

- [Hostel Booking PMS Research](../reports/researcher-260201-2254-hostel-booking-pms-research.md) - Search UX best practices
- [Tech Stack](../../docs/tech-stack.md) - PostgreSQL FTS + PostGIS for MVP
- [Phase 05](phase-05-property-inventory-hostels-rooms-beds-amenities.md) - Property/Room/Bed data model

## Overview

**Priority:** P1 - Critical Path
**Status:** Pending
**Description:** Build customer-facing hostel search with PostgreSQL Full-Text Search, PostGIS geo-spatial queries (radius search, distance from landmarks), faceted filtering (price, amenities, room type, rating), and sorting. MVP approach: no Elasticsearch until 500+ hostels.

## Key Insights

- PostgreSQL FTS + `pg_trgm` handles fuzzy/typo-tolerant search for MVP scale
- PostGIS `ST_DWithin` for radius search; `ST_Distance` for distance sort
- Faceted filters with result counts prevent dead-end searches (UX research finding)
- Search query < 200ms for 500 hostels is achievable with proper indexing
- Vietnamese text search requires `unaccent` extension for diacritic handling
- Materialized views for search results improve read performance

## Requirements

### Functional
- Text search: hostel name, city, description (with Vietnamese diacritic support)
- Location search: city autocomplete, radius from center point, distance from landmarks
- Date-range availability: only show properties with available beds for selected dates
- Filters: price range, room type, gender policy, amenities, rating range, property features
- Sort: price (asc/desc), distance, rating, popularity (booking count)
- Faceted filter counts: show result count per filter option
- Search suggestions/autocomplete as user types
- Pagination: cursor-based for performance

### Non-Functional
- Search response < 200ms for 500 hostels
- Autocomplete response < 100ms
- Support Vietnamese diacritics (e.g., "Ha Noi" = "Ha Noi")
- Cursor-based pagination (no OFFSET for large result sets)

## Architecture

### Search Query Pipeline

```
User Input -> Sanitize -> Build Query
                            ├── FTS: to_tsvector('vietnamese', name || description)
                            ├── Geo: ST_DWithin(coordinates, point, radius)
                            ├── Availability: LEFT JOIN booking_beds WHERE dates available
                            ├── Filters: WHERE price BETWEEN, amenities @>, rating >=
                            ├── Sort: ORDER BY distance/price/rating
                            └── Paginate: WHERE id > cursor LIMIT 20
                                  -> Return results + facet counts + next cursor
```

### Key Indexes

```sql
-- Full-text search index
CREATE INDEX idx_properties_search ON properties
  USING GIN (to_tsvector('simple', coalesce(name,'') || ' ' || coalesce(city,'') || ' ' || coalesce(description,'')));

-- Trigram index for fuzzy matching
CREATE INDEX idx_properties_name_trgm ON properties USING GIN (name gin_trgm_ops);

-- PostGIS spatial index
CREATE INDEX idx_properties_coordinates ON properties USING GIST (coordinates);

-- Price range index
CREATE INDEX idx_rooms_price ON rooms (tenant_id, base_price_per_night);

-- Availability composite index
CREATE INDEX idx_booking_beds_dates ON booking_beds (bed_id, check_in, check_out);
```

### Availability Check Query

```sql
-- Find beds available for date range
SELECT b.id FROM beds b
WHERE b.room_id = $1
  AND b.status = 'AVAILABLE'
  AND NOT EXISTS (
    SELECT 1 FROM booking_beds bb
    JOIN bookings bk ON bk.id = bb.booking_id
    WHERE bb.bed_id = b.id
      AND bk.status IN ('CONFIRMED', 'CHECKED_IN')
      AND bb.check_in < $3  -- requested check_out
      AND bb.check_out > $2 -- requested check_in
  );
```

## Related Code Files

### Create
- `apps/api/src/modules/search/search.module.ts`
- `apps/api/src/modules/search/search.controller.ts`
- `apps/api/src/modules/search/search.service.ts`
- `apps/api/src/modules/search/dto/search-query.dto.ts`
- `apps/api/src/modules/search/dto/search-result.dto.ts`
- `apps/api/src/modules/search/helpers/build-search-query.helper.ts`
- `apps/api/src/modules/search/helpers/build-facet-counts.helper.ts`
- `apps/api/prisma/migrations/xxx_add_search_indexes.sql` - FTS + GiST indexes
- `apps/web/src/app/(customer)/search/page.tsx` - Search results page
- `apps/web/src/components/search/search-bar.tsx`
- `apps/web/src/components/search/filter-sidebar.tsx`
- `apps/web/src/components/search/property-card.tsx`
- `apps/web/src/components/search/map-view.tsx`
- `packages/shared/src/types/search-types.ts`

### Modify
- `apps/api/src/app.module.ts` - Import SearchModule
- `apps/api/prisma/schema.prisma` - Add search-related fields if needed

## Implementation Steps

1. **Enable PostgreSQL extensions**
   ```sql
   CREATE EXTENSION IF NOT EXISTS pg_trgm;
   CREATE EXTENSION IF NOT EXISTS unaccent;
   -- PostGIS already enabled from Phase 02
   ```

2. **Create search indexes migration**
   - FTS index on property name + city + description
   - Trigram index for fuzzy matching
   - GiST index on coordinates (PostGIS)
   - Composite indexes on price, availability

3. **Implement SearchService**
   ```typescript
   @Injectable()
   export class SearchService {
     async search(query: SearchQueryDto): Promise<SearchResultDto> {
       const { text, lat, lng, radius, checkIn, checkOut, filters, sort, cursor } = query;
       // Build dynamic query with Prisma raw SQL
       // 1. FTS match
       // 2. Geo filter (ST_DWithin)
       // 3. Availability check
       // 4. Apply filters
       // 5. Sort + cursor pagination
       // 6. Compute facet counts (parallel query)
     }
   }
   ```

4. **Build availability checker**
   - Query booking_beds to find overlapping reservations
   - Return available bed count per room per property
   - Cache hot availability data in Redis (5-min TTL)

5. **Implement faceted filter counts**
   - Parallel query: count results per filter option (room type, amenity, price bucket)
   - Return counts alongside search results
   - Cache facet counts per search query (1-min TTL)

6. **Build search UI components (Next.js)**
   - Search bar: location input with autocomplete, date picker, guest count
   - Filter sidebar: collapsible sections, checkbox filters, price range slider
   - Property cards: image, name, rating, price, distance, available beds
   - Map view: property markers with popup cards (optional MVP)
   - Pagination: "Load More" with cursor-based fetching

7. **Vietnamese diacritic handling**
   ```sql
   -- Custom search function that strips diacritics
   CREATE OR REPLACE FUNCTION search_properties(query text)
   RETURNS SETOF properties AS $$
     SELECT * FROM properties
     WHERE to_tsvector('simple', unaccent(name || ' ' || city))
           @@ plainto_tsquery('simple', unaccent(query));
   $$ LANGUAGE sql;
   ```

8. **Implement autocomplete endpoint**
   - Trigram similarity on property name + city
   - Return top 5 suggestions < 100ms
   - Debounce on frontend (300ms)

## Todo List

- [ ] Enable pg_trgm and unaccent extensions
- [ ] Create search indexes migration (FTS, GiST, composite)
- [ ] Implement SearchService with dynamic query builder
- [ ] Build availability checker (date range overlap detection)
- [ ] Implement faceted filter counts
- [ ] Build Vietnamese diacritic-tolerant search
- [ ] Implement autocomplete endpoint with trigram similarity
- [ ] Build search bar component (location + dates + guests)
- [ ] Build filter sidebar with collapsible sections
- [ ] Build property card component
- [ ] Implement cursor-based pagination
- [ ] Add Redis caching for availability + facet counts
- [ ] Write search integration tests (text, geo, availability, filters)
- [ ] Performance test: < 200ms for 500 hostels

## Success Criteria

- Text search returns relevant results with Vietnamese diacritic tolerance
- Radius search correctly filters by distance from coordinates
- Availability check excludes fully booked properties for date range
- Faceted filters show accurate result counts
- Search response < 200ms with 500 hostels in database
- Autocomplete responds < 100ms
- Cursor pagination works without duplicates/gaps

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| FTS performance degrades > 500 hostels | Medium | High | Materialized view; migration path to Elasticsearch |
| Availability query slow with many bookings | Medium | Medium | Composite index; Redis cache for hot dates |
| Vietnamese tokenization issues | Medium | Medium | Use `simple` config + `unaccent`; test thoroughly |
| Facet count queries expensive | Medium | Low | Parallel execution; aggressive caching |

## Security Considerations

- Search endpoint is public (no auth required for browsing)
- Rate limit: 30 requests/min per IP for search
- SQL injection prevention: parameterized queries only (no string concatenation)
- Coordinates precision limited (no exact guest location tracking)
- Search results exclude DRAFT and SUSPENDED properties

## Next Steps

- Phase 07: Booking Engine (uses search results + availability data)
- Phase 09: Customer Dashboard (integrates search UI)
