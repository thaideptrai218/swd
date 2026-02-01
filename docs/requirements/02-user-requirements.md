# 2. User Requirements

## 2.1 Actors

### Actor Identification

| Actor ID | Actor Name | Type | Description |
|----------|-----------|------|-------------|
| A1 | Guest | Human User | Unauthenticated user browsing and searching for hostels |
| A2 | Registered Customer | Human User | Authenticated guest with account for bookings and reviews |
| A3 | Hostel Manager | Human User | Tenant administrator managing hostel properties and operations |
| A4 | Hostel Staff | Human User | Tenant employee handling check-in/out and daily operations |
| A5 | Platform Administrator | Human User | Super admin overseeing all tenants and platform operations |
| A6 | Stripe Payment System | External System | External payment processing service for transactions |
| A7 | Email Service | External System | Transactional email delivery service |
| A8 | SMS Service | External System | SMS notification delivery service |
| A9 | Scheduled Task | Timer | Time-based trigger for automated reports and maintenance |

### Actor Characteristics

#### A1: Guest
- **Type**: Human User
- **Role**: Unauthenticated visitor exploring hostel options
- **Goals**: Search for hostels, view availability, compare prices, read reviews
- **Frequency of Use**: As needed (travel planning)
- **Technical Expertise**: Intermediate (web/mobile navigation)
- **Three Question Test Results**:
  - ✓ External to system
  - ✓ Direct interaction with system (web/mobile interface)
  - ✓ Specific, well-defined role (unauthenticated browser)

#### A2: Registered Customer
- **Type**: Human User
- **Role**: Authenticated user with personal account
- **Goals**: Book accommodations, manage reservations, write reviews, view booking history
- **Frequency of Use**: Per booking, periodically for management
- **Technical Expertise**: Intermediate
- **Three Question Test Results**:
  - ✓ External to system
  - ✓ Direct interaction with system
  - ✓ Specific, well-defined role (authenticated customer)

#### A3: Hostel Manager
- **Type**: Human User
- **Role**: Tenant administrator for one or more hostel properties
- **Goals**: Manage inventory, view bookings, configure pricing, access reports, manage staff
- **Frequency of Use**: Daily
- **Technical Expertise**: Intermediate to Advanced
- **Three Question Test Results**:
  - ✓ External to system
  - ✓ Direct interaction with system
  - ✓ Specific, well-defined role (tenant admin)

#### A4: Hostel Staff
- **Type**: Human User
- **Role**: Front desk and operational staff
- **Goals**: Process check-ins/check-outs, view daily bookings, update room status
- **Frequency of Use**: Daily (per shift)
- **Technical Expertise**: Basic to Intermediate
- **Three Question Test Results**:
  - ✓ External to system
  - ✓ Direct interaction with system
  - ✓ Specific, well-defined role (operational staff)

#### A5: Platform Administrator
- **Type**: Human User
- **Role**: Super administrator for the entire SaaS platform
- **Goals**: Onboard tenants, manage subscriptions, oversee platform health, access system-wide analytics
- **Frequency of Use**: Daily
- **Technical Expertise**: Advanced
- **Three Question Test Results**:
  - ✓ External to system
  - ✓ Direct interaction with system
  - ✓ Specific, well-defined role (platform super admin)

#### A6: Stripe Payment System
- **Type**: External System
- **Role**: Payment processing gateway
- **Goals**: Process payment transactions, handle webhooks, manage refunds
- **Frequency of Use**: Per transaction
- **Technical Expertise**: N/A (automated system)
- **Three Question Test Results**:
  - ✓ External to system
  - ✓ Direct interaction with system (API/webhooks)
  - ✓ Specific, well-defined role (payment processor)

#### A7: Email Service
- **Type**: External System
- **Role**: Transactional email delivery
- **Goals**: Send booking confirmations, notifications, password resets
- **Frequency of Use**: Per event
- **Technical Expertise**: N/A (automated system)
- **Three Question Test Results**:
  - ✓ External to system
  - ✓ Direct interaction with system (API)
  - ✓ Specific, well-defined role (email delivery)

#### A8: SMS Service
- **Type**: External System
- **Role**: SMS notification delivery
- **Goals**: Send booking confirmations, urgent alerts
- **Frequency of Use**: Per event
- **Technical Expertise**: N/A (automated system)
- **Three Question Test Results**:
  - ✓ External to system
  - ✓ Direct interaction with system (API)
  - ✓ Specific, well-defined role (SMS delivery)

#### A9: Scheduled Task
- **Type**: Timer
- **Role**: Automated time-based triggers
- **Goals**: Generate daily reports, update availability, process expiring reservations
- **Frequency of Use**: Scheduled (daily/hourly)
- **Technical Expertise**: N/A (automated trigger)
- **Three Question Test Results**:
  - ✓ External to system (time is external)
  - ✓ Direct interaction with system (triggers events)
  - ✓ Specific, well-defined role (scheduled automation)

## 2.2 Use Cases

### Use Case Overview

| UC ID | Use Case Name | Primary Actor | Priority | Status |
|-------|--------------|---------------|----------|--------|
| UC-01 | Search Hostels | Guest | High | Draft |
| UC-02 | View Hostel Details | Guest | High | Draft |
| UC-03 | Register Account | Guest | Medium | Draft |
| UC-04 | Authenticate | Guest | High | Draft |
| UC-05 | Create Booking | Registered Customer | High | Draft |
| UC-06 | Process Payment | Registered Customer | High | Draft |
| UC-07 | View Booking History | Registered Customer | Medium | Draft |
| UC-08 | Cancel Booking | Registered Customer | Medium | Draft |
| UC-09 | Submit Review | Registered Customer | Medium | Draft |
| UC-10 | Manage Property | Hostel Manager | High | Draft |
| UC-11 | Configure Pricing | Hostel Manager | High | Draft |
| UC-12 | View Booking Reports | Hostel Manager | High | Draft |
| UC-13 | Manage Staff Accounts | Hostel Manager | Medium | Draft |
| UC-14 | Process Check-In | Hostel Staff | High | Draft |
| UC-15 | Process Check-Out | Hostel Staff | High | Draft |
| UC-16 | Update Room Status | Hostel Staff | Medium | Draft |
| UC-17 | Onboard Tenant | Platform Administrator | High | Draft |
| UC-18 | Manage Subscriptions | Platform Administrator | High | Draft |
| UC-19 | View Platform Analytics | Platform Administrator | Medium | Draft |
| UC-20 | Generate Daily Reports | Scheduled Task | Medium | Draft |

### Use Case Packages

#### Guest Package
- UC-01: Search Hostels
- UC-02: View Hostel Details
- UC-03: Register Account
- UC-04: Authenticate

#### Customer Package
- UC-05: Create Booking
- UC-06: Process Payment
- UC-07: View Booking History
- UC-08: Cancel Booking
- UC-09: Submit Review

#### Hostel Manager Package
- UC-10: Manage Property
- UC-11: Configure Pricing
- UC-12: View Booking Reports
- UC-13: Manage Staff Accounts

#### Hostel Staff Package
- UC-14: Process Check-In
- UC-15: Process Check-Out
- UC-16: Update Room Status

#### Platform Administrator Package
- UC-17: Onboard Tenant
- UC-18: Manage Subscriptions
- UC-19: View Platform Analytics

#### Automated Package
- UC-20: Generate Daily Reports

## 2.3 Use Case Diagrams

### Overall System Use Case Diagram

```mermaid
graph TB
    Guest([Guest])
    Customer([Registered Customer])
    Manager([Hostel Manager])
    Staff([Hostel Staff])
    Admin([Platform Administrator])
    Stripe([Stripe Payment System])
    Email([Email Service])
    SMS([SMS Service])
    Timer([Scheduled Task])

    subgraph System["Hostel Management & Search SaaS Platform"]
        UC01[UC-01: Search Hostels]
        UC02[UC-02: View Hostel Details]
        UC03[UC-03: Register Account]
        UC04[UC-04: Authenticate]
        UC05[UC-05: Create Booking]
        UC06[UC-06: Process Payment]
        UC07[UC-07: View Booking History]
        UC08[UC-08: Cancel Booking]
        UC09[UC-09: Submit Review]
        UC10[UC-10: Manage Property]
        UC11[UC-11: Configure Pricing]
        UC12[UC-12: View Booking Reports]
        UC13[UC-13: Manage Staff Accounts]
        UC14[UC-14: Process Check-In]
        UC15[UC-15: Process Check-Out]
        UC16[UC-16: Update Room Status]
        UC17[UC-17: Onboard Tenant]
        UC18[UC-18: Manage Subscriptions]
        UC19[UC-19: View Platform Analytics]
        UC20[UC-20: Generate Daily Reports]
    end

    Guest --> UC01
    Guest --> UC02
    Guest --> UC03
    Guest --> UC04

    Customer --> UC05
    Customer --> UC06
    Customer --> UC07
    Customer --> UC08
    Customer --> UC09

    Manager --> UC10
    Manager --> UC11
    Manager --> UC12
    Manager --> UC13

    Staff --> UC14
    Staff --> UC15
    Staff --> UC16

    Admin --> UC17
    Admin --> UC18
    Admin --> UC19

    Timer --> UC20

    UC06 --> Stripe
    UC05 -.Email.-> Email
    UC06 -.Email.-> Email
    UC08 -.Email.-> Email
    UC14 -.SMS.-> SMS
    UC15 -.SMS.-> SMS
```

### Package Diagrams

#### Guest Package Diagram
```mermaid
graph TB
    Guest([Guest])

    subgraph GuestPackage["Guest Package"]
        UC01[UC-01: Search Hostels]
        UC02[UC-02: View Hostel Details]
        UC03[UC-03: Register Account]
        UC04[UC-04: Authenticate]
    end

    Guest --> UC01
    Guest --> UC02
    Guest --> UC03
    Guest --> UC04

    UC01 -.include.-> UC02
    UC03 -.extend.-> UC04
```

#### Customer Package Diagram
```mermaid
graph TB
    Customer([Registered Customer])
    Stripe([Stripe Payment System])

    subgraph CustomerPackage["Customer Package"]
        UC05[UC-05: Create Booking]
        UC06[UC-06: Process Payment]
        UC07[UC-07: View Booking History]
        UC08[UC-08: Cancel Booking]
        UC09[UC-09: Submit Review]
    end

    Customer --> UC05
    Customer --> UC06
    Customer --> UC07
    Customer --> UC08
    Customer --> UC09

    UC05 --> UC06
    UC06 --> Stripe
    UC08 -.include.-> UC07
    UC09 -.extend.-> UC05
```

#### Hostel Manager Package Diagram
```mermaid
graph TB
    Manager([Hostel Manager])

    subgraph ManagerPackage["Hostel Manager Package"]
        UC10[UC-10: Manage Property]
        UC11[UC-11: Configure Pricing]
        UC12[UC-12: View Booking Reports]
        UC13[UC-13: Manage Staff Accounts]
    end

    Manager --> UC10
    Manager --> UC11
    Manager --> UC12
    Manager --> UC13

    UC10 -.include.-> UC11
```

#### Hostel Staff Package Diagram
```mermaid
graph TB
    Staff([Hostel Staff])

    subgraph StaffPackage["Hostel Staff Package"]
        UC14[UC-14: Process Check-In]
        UC15[UC-15: Process Check-Out]
        UC16[UC-16: Update Room Status]
    end

    Staff --> UC14
    Staff --> UC15
    Staff --> UC16

    UC14 -.include.-> UC16
    UC15 -.include.-> UC16
```

#### Platform Administrator Package Diagram
```mermaid
graph TB
    Admin([Platform Administrator])

    subgraph AdminPackage["Platform Administrator Package"]
        UC17[UC-17: Onboard Tenant]
        UC18[UC-18: Manage Subscriptions]
        UC19[UC-19: View Platform Analytics]
    end

    Admin --> UC17
    Admin --> UC18
    Admin --> UC19

    UC17 -.include.-> UC18
```

## 2.4 Use Case Specifications

Detailed use case specifications are maintained in separate files:
- [UC-01-search-hostels.md](./use-cases/UC-01-search-hostels.md)
- [UC-02-view-hostel-details.md](./use-cases/UC-02-view-hostel-details.md)
- [UC-03-register-account.md](./use-cases/UC-03-register-account.md)
- [UC-04-authenticate.md](./use-cases/UC-04-authenticate.md)
- [UC-05-create-booking.md](./use-cases/UC-05-create-booking.md)
- [UC-06-process-payment.md](./use-cases/UC-06-process-payment.md)
- [UC-07-view-booking-history.md](./use-cases/UC-07-view-booking-history.md)
- [UC-08-cancel-booking.md](./use-cases/UC-08-cancel-booking.md)
- [UC-09-submit-review.md](./use-cases/UC-09-submit-review.md)
- [UC-10-manage-property.md](./use-cases/UC-10-manage-property.md)
- [UC-11-configure-pricing.md](./use-cases/UC-11-configure-pricing.md)
- [UC-12-view-booking-reports.md](./use-cases/UC-12-view-booking-reports.md)
- [UC-13-manage-staff-accounts.md](./use-cases/UC-13-manage-staff-accounts.md)
- [UC-14-process-check-in.md](./use-cases/UC-14-process-check-in.md)
- [UC-15-process-check-out.md](./use-cases/UC-15-process-check-out.md)
- [UC-16-update-room-status.md](./use-cases/UC-16-update-room-status.md)
- [UC-17-onboard-tenant.md](./use-cases/UC-17-onboard-tenant.md)
- [UC-18-manage-subscriptions.md](./use-cases/UC-18-manage-subscriptions.md)
- [UC-19-view-platform-analytics.md](./use-cases/UC-19-view-platform-analytics.md)
- [UC-20-generate-daily-reports.md](./use-cases/UC-20-generate-daily-reports.md)

---
*Actor validation ensures proper black box modeling. All actors must pass the three-question test.*
