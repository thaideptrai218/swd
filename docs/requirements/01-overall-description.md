# 1. Overall Description

## 1.1 Product Perspective

**System Context:**
The Hostel Management & Search SaaS Platform is a multi-tenant B2B2C platform that serves two primary customer segments:
1. **Hostel Operators (Tenants)**: Businesses that list and manage their hostel properties
2. **Travelers (End Customers)**: Individuals searching for and booking hostel accommodations

The platform operates as a standalone SaaS application with integrations to external services for payments, notifications, and analytics.

**System Interfaces:**
- **Stripe Payment System**: Processes booking payments and tenant subscription billing
- **Email Service (SendGrid)**: Sends transactional emails (confirmations, notifications)
- **SMS Service (Twilio)**: Sends urgent notifications (check-in/out confirmations)
- **Maps Provider (Google Maps)**: Displays hostel locations and nearby points of interest

**User Interfaces:**
- **Customer Web Interface**: Responsive web application for hostel search and booking
- **Hostel Dashboard**: Web-based property management system for tenants
- **Admin Panel**: Platform administration interface for super administrators
- **Mobile-First Design**: All interfaces optimized for mobile devices (60%+ expected traffic)

**Hardware Interfaces:**
- No specialized hardware required
- Standard web browser compatibility (Chrome, Firefox, Safari, Edge)
- Mobile device compatibility (iOS 14+, Android 10+)

**Software Interfaces:**
- **Web Browsers**: Modern browsers with JavaScript enabled
- **Payment Gateway**: Stripe API integration
- **Email Service**: SendGrid API integration
- **SMS Service**: Twilio API integration

**Communications Interfaces:**
- **HTTPS/TLS 1.3**: Secure communication for all data transmission
- **REST API**: JSON-based API for client-server communication
- **WebSocket**: Real-time updates for availability and notifications

## 1.2 Product Functions

### Customer-Facing Functions
- **Search and Discovery**: Search hostels by location, dates, guest count, with filters for price, amenities, and property type
- **Booking Management**: Create, view, modify, and cancel hostel bookings
- **Payment Processing**: Secure payment processing for booking deposits and full payments
- **Reviews and Ratings**: Submit and view verified guest reviews with multi-category ratings
- **User Accounts**: Registration, authentication, profile management, booking history

### Hostel Management Functions
- **Property Management**: Create and update hostel listings with photos, descriptions, amenities, and location
- **Inventory Management**: Manage room types, bed configurations, and availability
- **Pricing Management**: Configure base rates, seasonal pricing, weekend adjustments, and special event pricing
- **Booking Management**: View, modify, and manage incoming bookings with check-in/check-out processing
- **Staff Management**: Create and manage staff accounts with role-based permissions
- **Reporting and Analytics**: View occupancy, revenue, arrival/departure reports with export capabilities

### Platform Administration Functions
- **Tenant Management**: Onboard new hostel operators, configure tenant settings, manage subscription tiers
- **Subscription Management**: Manage tenant subscriptions, upgrades, downgrades, and billing
- **Platform Analytics**: View platform-wide metrics including tenant growth, total bookings, and revenue trends
- **System Monitoring**: Monitor system health, performance, and usage patterns

## 1.3 User Characteristics

### Primary Users

**Guest / Customer (End Traveler)**
- **Education**: Varied (high school to postgraduate)
- **Experience**: Basic to intermediate web/mobile proficiency
- **Technical Expertise**: Consumer-grade technology users
- **Goals**: Find affordable accommodation, compare options, book securely
- **Frequency**: Per travel occasion (occasional to frequent travelers)
- **Context**: Often searching on mobile devices, may be in different time zones

**Hostel Manager (Tenant Administrator)**
- **Education**: High school to university level
- **Experience**: Intermediate web application proficiency
- **Technical Expertise**: Business management focus, moderate technical comfort
- **Goals**: Manage inventory efficiently, maximize occupancy, streamline operations
- **Frequency**: Daily active usage
- **Context**: Office-based or mobile property management

**Hostel Staff (Front Desk / Operations)**
- **Education**: High school or equivalent
- **Experience**: Basic to intermediate mobile/web proficiency
- **Technical Expertise**: Task-focused, prefers simple interfaces
- **Goals**: Process check-ins/check-outs quickly, update room status accurately
- **Frequency**: Daily active usage (per shift)
- **Context**: Fast-paced environment, mobile/tablet usage common

### Secondary Users

**Platform Administrator (Super Admin)**
- **Education**: University level (technical background preferred)
- **Experience**: Advanced web application proficiency
- **Technical Expertise**: System administration, analytics, business operations
- **Goals**: Maintain platform health, support tenants, optimize performance
- **Frequency**: Daily active usage
- **Context**: Office-based, comprehensive system access

## 1.4 Constraints

### Regulatory Constraints
- **GDPR**: Must comply with EU data protection regulations for European users
- **PCI DSS**: Must comply with payment card industry security standards
- **Vietnam Regulations**: As a Vietnam-launch platform, must comply with local business and tourism regulations
- **Data Localization**: May require data residency within Vietnam depending on regulatory interpretation

### Technical Constraints
- **Multi-Tenancy**: Must ensure strict data isolation between tenants (Row-Level Security)
- **Mobile-First**: All interfaces must be fully functional on mobile devices
- **Browser Compatibility**: Must support last 2 versions of major browsers
- **Bed-Level Inventory**: Must model beds as first-class entities (room-level insufficient for dorms)
- **No Raw Card Data**: Must never store raw payment card data (Stripe tokenization only)

### Design Constraints
- **Black Box Modeling**: Requirements must not include implementation details
- **RESTful API**: API design must follow REST principles
- **Responsive Design**: All interfaces must use responsive design principles
- **Accessibility**: WCAG 2.1 Level AA compliance required
- **Internationalization**: Initial launch in Vietnamese and English, extensible to other languages

### Business Constraints
- **Timeline**: MVP target launch within 6 months
- **Market**: Initial focus on Vietnam hostel market
- **Subscription Tiers**: Free, Pro, and Enterprise tier structure
- **Commission**: Platform commission on each booking (percentage TBD)
- **Multi-Property Support**: Must support tenants managing 50+ properties

## 1.5 Assumptions and Dependencies

### Assumptions
- **Market Demand**: Sufficient market demand for hostel booking platform in Vietnam
- **Tenant Adoption**: Hostel operators willing to adopt SaaS platform over legacy systems
- **Internet Connectivity**: Target users have reliable internet access (mobile or broadband)
- **Payment Acceptance**: Customers comfortable with online payment processing
- **Device Ownership**: Target users own smartphones or computers with modern browsers
- **English Proficiency**: Hostel staff have basic English proficiency for platform usage
- **Regulatory Stability**: No significant changes to tourism or e-commerce regulations during development

### Dependencies

**External Service Dependencies**
- **Stripe**: Payment processing gateway must remain operational and available in Vietnam
- **SendGrid**: Email delivery service must maintain acceptable deliverability rates
- **Twilio**: SMS service must support Vietnam phone numbers
- **Google Maps**: Maps API must provide accurate location data for Vietnam
- **Cloud Infrastructure**: AWS (or alternative) must maintain service level agreements

**Third-Party Library Dependencies**
- **Next.js 15**: Framework must remain stable and supported
- **NestJS**: Backend framework must remain stable and supported
- **Prisma ORM**: ORM must support PostgreSQL Row-Level Security features
- **PostgreSQL 16**: Database must support required features (RLS, PostGIS, FTS)
- **Stripe SDK**: Must maintain compatibility with Stripe API updates

**Data Dependencies**
- **Mapping Data**: Accurate geolocation data for Vietnam hostel locations
- **Exchange Rates**: If supporting multi-currency, requires reliable exchange rate data
- **Calendar Data**: Holiday and event calendar data for dynamic pricing

### Critical Success Factors
- **Tenant Acquisition**: Successful onboarding of initial hostels to build inventory
- **User Experience**: Intuitive search and booking flow to drive conversion
- **Reliability**: System availability and performance during peak booking periods
- **Mobile Experience**: Optimized mobile experience for on-the-go bookings
- **Payment Success**: High payment transaction success rates
- **Search Relevance**: Accurate search results with relevant sorting and filtering

---
*This section establishes context for detailed requirements that follow.*
