---
phase: 5
title: "Property & Inventory - Hostels, Rooms, Beds, Amenities"
status: pending
priority: P1
effort: 28h
dependencies: [4]
blocks: [6, 7, 9, 10]
---

# Phase 05: Property & Inventory - Hostels, Rooms, Beds, Amenities

## Context Links

- [Hostel Booking PMS Research](../reports/researcher-260201-2254-hostel-booking-pms-research.md) - Bed-level inventory, amenities
- [Tech Stack](../../docs/tech-stack.md) - S3 for photos, PostGIS for coordinates
- [Phase 02](phase-02-database-schema-multitenant-models-rls.md) - Property/Room/Bed schema
- [Phase 04](phase-04-tenant-management-onboarding-subscription-tiers.md) - Tenant context, feature gates

## Overview

**Priority:** P1 - Critical Path
**Status:** Pending
**Description:** Implement the property management core: CRUD for properties (hostels), rooms, beds, and amenities. Bed-level inventory granularity. Image upload to S3. PostGIS coordinates for geo-search. Multi-property support per tenant.

## Key Insights

- Bed-level granularity prevents overbooking in dorm rooms (critical PMS insight)
- Gender policy per room (MIXED, FEMALE_ONLY, MALE_ONLY) is hostel-specific requirement
- Amenities are shared catalog + property-specific assignment (many-to-many)
- Image upload: resize on upload (thumbnail + full), store in S3, serve via CloudFront
- Property status lifecycle: DRAFT -> PUBLISHED -> SUSPENDED -> ARCHIVED
- Capacity enforcement tied to subscription tier limits

## Requirements

### Functional
- Property CRUD: name, address, description, coordinates (lat/lng), check-in/out times, policies
- Room CRUD: name, type (DORM/PRIVATE/FEMALE_DORM), capacity, base_price, gender policy
- Bed CRUD: label (Bed A1, A2...), position, status (AVAILABLE/OCCUPIED/MAINTENANCE)
- Amenity catalog: predefined (WiFi, AC, Breakfast, Kitchen, Lockers, etc.) + custom per property
- Image management: upload, reorder, set primary image, delete
- Bulk operations: bulk update bed status, bulk room pricing
- Capacity dashboard: total beds, available, occupied, maintenance per property

### Non-Functional
- Image upload < 5s for 5MB file
- Property listing query < 100ms
- Support 50+ properties per tenant
- Image resize to 3 sizes: thumbnail (150x150), medium (600x400), large (1200x800)

## Architecture

### Data Model

```
Property
├── name, slug, description, address
├── coordinates (PostGIS POINT)
├── check_in_time, check_out_time
├── cancellation_policy
├── status (DRAFT/PUBLISHED/SUSPENDED/ARCHIVED)
├── PropertyImage[] (url, position, is_primary)
├── PropertyAmenity[] -> Amenity (many-to-many)
└── Room[]
    ├── name, type, gender_policy, capacity
    ├── base_price_per_night, currency
    ├── RoomAmenity[] -> Amenity
    └── Bed[]
        ├── label, position, status
        └── BookingBed[] (availability tracking)
```

### Image Upload Flow

```
Client -> Pre-signed S3 URL (API) -> Direct upload to S3
                                         -> Lambda trigger: resize to 3 sizes
                                         -> CloudFront CDN delivery
```

## Related Code Files

### Create
- `apps/api/src/modules/property/property.module.ts`
- `apps/api/src/modules/property/property.controller.ts`
- `apps/api/src/modules/property/property.service.ts`
- `apps/api/src/modules/property/dto/` - Create/Update DTOs
- `apps/api/src/modules/room/room.module.ts`
- `apps/api/src/modules/room/room.controller.ts`
- `apps/api/src/modules/room/room.service.ts`
- `apps/api/src/modules/bed/bed.module.ts`
- `apps/api/src/modules/bed/bed.controller.ts`
- `apps/api/src/modules/bed/bed.service.ts`
- `apps/api/src/modules/amenity/amenity.module.ts`
- `apps/api/src/modules/amenity/amenity.service.ts`
- `apps/api/src/modules/upload/upload.module.ts`
- `apps/api/src/modules/upload/upload.service.ts` - S3 presigned URL generation
- `packages/shared/src/types/property-types.ts`
- `packages/shared/src/constants/amenity-catalog.ts`

### Modify
- `apps/api/src/app.module.ts` - Import property/room/bed/amenity/upload modules

## Implementation Steps

1. **Create Property module**
   - CRUD endpoints with tenant scoping
   - Slug generation from name (unique within tenant)
   - PostGIS coordinate storage (`ST_MakePoint(lng, lat)`)
   - Status management with validation transitions
   - Feature gate: enforce property count limit per tier

2. **Create Room module**
   - CRUD with property_id scoping
   - Room type + gender policy validation
   - Auto-calculate capacity from bed count
   - Base price per night with currency

3. **Create Bed module**
   - CRUD with room_id scoping
   - Auto-label generation (Bed A1, A2... based on room)
   - Status management (AVAILABLE, OCCUPIED, MAINTENANCE, OUT_OF_SERVICE)
   - Bulk status update endpoint
   - Feature gate: enforce bed count limit per tier

4. **Create Amenity module**
   - Predefined amenity catalog (seed data)
   - Many-to-many assignment to properties and rooms
   - Categories: GENERAL, ROOM, BATHROOM, KITCHEN, OUTDOOR, SERVICES

5. **Implement image upload service**
   ```typescript
   @Injectable()
   export class UploadService {
     async getPresignedUrl(tenantId: string, fileName: string): Promise<string> {
       const key = `tenants/${tenantId}/properties/${fileName}`;
       return this.s3.getSignedUrl('putObject', {
         Bucket: process.env.S3_BUCKET,
         Key: key,
         Expires: 300, // 5 min
         ContentType: 'image/*',
       });
     }
   }
   ```

6. **Create capacity dashboard endpoint**
   ```sql
   SELECT
     p.id, p.name,
     COUNT(b.id) as total_beds,
     COUNT(CASE WHEN b.status = 'AVAILABLE' THEN 1 END) as available,
     COUNT(CASE WHEN b.status = 'OCCUPIED' THEN 1 END) as occupied
   FROM properties p
   JOIN rooms r ON r.property_id = p.id
   JOIN beds b ON b.room_id = r.id
   WHERE p.tenant_id = $1
   GROUP BY p.id;
   ```

7. **Seed amenity catalog**
   ```typescript
   const amenities = [
     { name: 'Free WiFi', category: 'GENERAL', icon: 'wifi' },
     { name: 'Air Conditioning', category: 'ROOM', icon: 'snowflake' },
     { name: 'Breakfast Included', category: 'SERVICES', icon: 'coffee' },
     { name: 'Personal Lockers', category: 'ROOM', icon: 'lock' },
     { name: 'Shared Kitchen', category: 'KITCHEN', icon: 'utensils' },
     // ...
   ];
   ```

## Todo List

- [ ] Create PropertyModule with CRUD endpoints
- [ ] Implement PostGIS coordinate storage
- [ ] Create RoomModule with type/gender policy validation
- [ ] Create BedModule with auto-labeling
- [ ] Implement bulk bed status update
- [ ] Create AmenityModule with catalog seeding
- [ ] Implement S3 presigned URL upload service
- [ ] Create Lambda for image resizing (3 sizes)
- [ ] Build capacity dashboard query
- [ ] Enforce tier limits (property count, bed count)
- [ ] Write property/room/bed CRUD tests
- [ ] Write image upload integration test
- [ ] Test multi-property tenant scenario (50+ properties)

## Success Criteria

- Full CRUD for property/room/bed with tenant isolation
- PostGIS coordinates stored and queryable
- Image upload via presigned URL works end-to-end
- Capacity dashboard returns correct counts
- Tier limits enforced (FREE: 1 property/20 beds)
- Amenity catalog seeded and assignable
- Bed-level inventory tracks individual bed status

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| S3 presigned URL expiry issues | Low | Medium | 5-min expiry + retry on 403 |
| PostGIS query performance | Low | Medium | GiST index on coordinates |
| Image resize Lambda timeout | Low | Low | 30s timeout; queue retry |
| Bulk update race condition | Medium | Medium | Optimistic locking on bed status |

## Security Considerations

- S3 bucket private; access only via presigned URLs or CloudFront signed URLs
- Image upload restricted to 10MB max; content-type validation (JPEG/PNG/WebP only)
- Property data tenant-isolated via RLS
- Only HOSTEL_ADMIN can create/update properties; HOSTEL_STAFF can view
- Coordinate precision limited to 4 decimal places (11m accuracy; sufficient for hostel location)

## Next Steps

- Phase 06: Search & Filtering (uses property data + PostGIS coordinates)
- Phase 07: Booking Engine (uses bed-level inventory)
- Phase 10: Hostel Dashboard (property management UI)
