# Software Requirements Specification

**Project**: Hostel Management & Search SaaS Platform
**Version**: 1.0
**Date**: 2026-02-01
**Status**: Draft
**Methodology**: COMET (Cooperative Object Modeling and Enterprise Taxonomy)

---

## Document Information

| Field | Value |
|-------|-------|
| **Project Name** | Hostel Management & Search SaaS Platform |
| **Document Version** | 1.0 Draft |
| **Created Date** | 2026-02-01 |
| **Last Modified** | 2026-02-01 |
| **Author** | Requirements Analyst |
| **Methodology** | COMET Black Box Requirements Modeling |

---

## Table of Contents

| Section | File | Description |
|---------|------|-------------|
| 1. Overall Description | [01-overall-description.md](./01-overall-description.md) | Product perspective, functions, user characteristics, constraints, assumptions |
| 2. User Requirements | [02-user-requirements.md](./02-user-requirements.md) | Actors, use cases, use case diagrams |
| 3. Functional Requirements | [03-functional-requirements.md](./03-functional-requirements.md) | Screen flows, feature specifications (FR-001 to FR-020) |
| 4. Non-Functional Requirements | [04-non-functional-requirements.md](./04-non-functional-requirements.md) | Performance, security, usability, reliability, scalability (Planguage format) |
| 5. Other Requirements | [05-business-rules-compliance.md](./05-business-rules-compliance.md) | Business rules, compliance, legal requirements |

---

## Use Case Specifications

Detailed use case specifications are maintained in separate files:

| ID | Use Case | File |
|----|----------|------|
| UC-01 | Search Hostels | [UC-01-search-hostels.md](./use-cases/UC-01-search-hostels.md) |
| UC-02 | View Hostel Details | [UC-02-view-hostel-details.md](./use-cases/UC-02-view-hostel-details.md) |
| UC-03 | Register Customer Account | [UC-03-register-customer-account.md](./use-cases/UC-03-register-customer-account.md) |
| UC-04 | Authenticate User | [UC-04-authenticate-user.md](./use-cases/UC-04-authenticate-user.md) |
| UC-05 | Create Hotel Booking | [UC-05-create-hotel-booking.md](./use-cases/UC-05-create-hotel-booking.md) |
| UC-06 | Process Stripe Payment | [UC-06-process-stripe-payment.md](./use-cases/UC-06-process-stripe-payment.md) |
| UC-07 | View Customer Booking History | [UC-07-view-customer-booking-history.md](./use-cases/UC-07-view-customer-booking-history.md) |
| UC-08 | Cancel Customer Booking | [UC-08-cancel-customer-booking.md](./use-cases/UC-08-cancel-customer-booking.md) |
| UC-09 | Submit Hostel Review | [UC-09-submit-hostel-review.md](./use-cases/UC-09-submit-hostel-review.md) |
| UC-10 | Manage Hostel Property | [UC-10-manage-hostel-property.md](./use-cases/UC-10-manage-hostel-property.md) |
| UC-11 | Configure Hostel Room Pricing | [UC-11-configure-hostel-room-pricing.md](./use-cases/UC-11-configure-hostel-room-pricing.md) |
| UC-12 | View Hostel Booking Reports | [UC-12-view-hostel-booking-reports.md](./use-cases/UC-12-view-hostel-booking-reports.md) |
| UC-13 | Manage Hostel Staff Accounts | [UC-13-manage-hostel-staff-accounts.md](./use-cases/UC-13-manage-hostel-staff-accounts.md) |
| UC-14 | Process Guest Check-In | [UC-14-process-guest-check-in.md](./use-cases/UC-14-process-guest-check-in.md) |
| UC-15 | Process Guest Check-Out | [UC-15-process-guest-check-out.md](./use-cases/UC-15-process-guest-check-out.md) |
| UC-16 | Update Room Bed Status | [UC-16-update-room-bed-status.md](./use-cases/UC-16-update-room-bed-status.md) |
| UC-17 | Onboard Tenant Account | [UC-17-onboard-tenant-account.md](./use-cases/UC-17-onboard-tenant-account.md) |
| UC-18 | Manage Tenant Subscriptions | [UC-18-manage-tenant-subscriptions.md](./use-cases/UC-18-manage-tenant-subscriptions.md) |
| UC-19 | View Platform Analytics Dashboard | [UC-19-view-platform-analytics-dashboard.md](./use-cases/UC-19-view-platform-analytics-dashboard.md) |
| UC-20 | Generate Daily Tenant Reports | [UC-20-generate-daily-tenant-reports.md](./use-cases/UC-20-generate-daily-tenant-reports.md) |

---

## Executive Summary

### Product Overview

The Hostel Management & Search SaaS Platform is a multi-tenant B2B2C platform serving:
- **Hostel Operators (Tenants)**: Manage properties, inventory, pricing, and bookings
- **Travelers (Customers)**: Search, compare, and book hostel accommodations

### Key Features

**Customer-Facing:**
- Search and discovery with filters (location, dates, price, amenities)
- Secure booking with integrated payment processing
- Verified reviews and ratings from actual guests
- User accounts with booking history and management

**Hostel Management:**
- Property management with photos and descriptions
- Bed-level inventory management (critical for dorms)
- Dynamic pricing (seasonal, weekend, special events)
- Staff accounts with role-based permissions
- Analytics and reporting

**Platform Administration:**
- Multi-tenant management with subscription tiers
- Platform-wide analytics and monitoring
- Tenant onboarding and support

### Actors Identified (9)

| ID | Actor | Type | Description |
|----|-------|------|-------------|
| A1 | Guest | Human User | Unauthenticated user browsing and searching |
| A2 | Registered Customer | Human User | Authenticated guest with account |
| A3 | Hostel Manager | Human User | Tenant administrator |
| A4 | Hostel Staff | Human User | Front desk and operational staff |
| A5 | Platform Administrator | Human User | Super admin for platform |
| A6 | Stripe Payment System | External System | Payment processing |
| A7 | Email Service | External System | Transactional emails |
| A8 | SMS Service | External System | SMS notifications |
| A9 | Scheduled Task | Timer | Automated time-based triggers |

### Use Cases Defined (20)

**Guest Package (4):** UC-01 Search Hostels, UC-02 View Hostel Details, UC-03 Register Account, UC-04 Authenticate

**Customer Package (5):** UC-05 Create Booking, UC-06 Process Payment, UC-07 View Booking History, UC-08 Cancel Booking, UC-09 Submit Review

**Hostel Manager Package (4):** UC-10 Manage Property, UC-11 Configure Pricing, UC-12 View Reports, UC-13 Manage Staff

**Hostel Staff Package (3):** UC-14 Process Check-In, UC-15 Process Check-Out, UC-16 Update Room Status

**Platform Admin Package (3):** UC-17 Onboard Tenant, UC-18 Manage Subscriptions, UC-19 View Platform Analytics

**Automated Package (1):** UC-20 Generate Daily Reports

### Business Rules Defined (22)

Key rules include: search validation, cancellation policy, account verification, payment authorization, multi-tenant isolation, check-in/out times, review eligibility, pricing rules, subscription limits, session timeout, password requirements, photo limits, booking modification, overbooking prevention, staff permissions, email communications, data retention, platform commission, content moderation, daily reports, tenant approval, failed login lockout.

### Compliance Requirements

- **GDPR**: EU data protection compliance
- **PCI DSS**: Payment card security via Stripe
- **WCAG 2.1 Level AA**: Accessibility compliance
- **Vietnam Regulations**: Local business and tourism compliance

---

## Black Box Compliance Statement

This SRS follows COMET black box modeling principles:
- All requirements focus on **WHAT** the system does (external behavior)
- No requirements describe **HOW** the system implements features
- No database, algorithm, or internal component details in specifications
- All use cases validated against black box rules

---

## Approval Status

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | | | |
| System Architect | | | |
| Lead Developer | | | |
| QA Lead | | | |

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-01 | Requirements Analyst | Initial SRS creation |

---

*This Software Requirements Specification follows COMET methodology for black box requirements modeling.*
*All actors validated using 3-question test. All use cases validated against 4 acceptance criteria.*
