# 5. Other Requirements

## 5.1 Business Rules

### BR-001: Search Criteria Validation

**Rule**: System shall validate all search inputs before processing.

**Rationale**: Ensures search quality and prevents system errors from invalid inputs.

**Constraints:**
- Location must be recognizable location name or coordinates
- Check-in date must be today or future date
- Check-out date must be at least one day after check-in
- Number of guests must be between 1-16
- Maximum stay length: 30 nights

**Exceptions:**
- Location autocomplete may suggest nearby locations
- System may suggest alternative dates if no availability

**Enforcement**: System validates at input stage, displays specific error messages for invalid inputs.

---

### BR-002: Booking Cancellation Policy

**Rule**: Customers may cancel bookings according to time-based refund policy.

**Rationale**: Balances customer flexibility with hostel revenue protection.

**Constraints:**
- More than 24 hours before check-in: 100% refund
- 12-24 hours before check-in: 50% refund
- Less than 12 hours before check-in: No refund
- Checked-in bookings: Cannot cancel through self-service

**Exceptions:**
- Force majeure events (natural disasters, travel restrictions): Full refund at any time
- Premium tier members: 12-hour cancellation window for full refund

**Enforcement**: System automatically calculates refund amount based on cancellation timestamp.

---

### BR-003: Account Verification Requirement

**Rule**: Users must verify email address before making bookings.

**Rationale**: Reduces fraud, ensures communication channel validity.

**Constraints:**
- Verification email sent within 1 minute of registration
- Verification link expires after 24 hours
- Unverified users can browse but cannot book

**Exceptions:**
- Corporate accounts verified through SSO integration
- Guest bookings (limited functionality, verified at booking time)

**Enforcement**: System checks verification status before allowing booking operations.

---

### BR-004: Payment Authorization Requirement

**Rule**: Payment must be authorized before booking confirmation.

**Rationale**: Ensures hostel receives guaranteed payment for inventory reservation.

**Constraints:**
- Payment authorization required for all bookings
- Payment captured 24 hours before check-in
- Failed authorization results in booking cancellation

**Exceptions:**
- Corporate accounts with net-30 payment terms (pre-approved)
- Loyalty program rewards bookings (pre-paid credits)

**Enforcement**: System integrates with Stripe for authorization-only capture flow.

---

### BR-005: Multi-Tenant Data Isolation

**Rule**: Each tenant's data must be strictly isolated from other tenants.

**Rationale**: Legal requirement, competitive protection, data security.

**Constraints:**
- Tenants can only access their own data
- Row-Level Security enforced at database layer
- Audit logs track all data access

**Exceptions:**
- Platform administrators can access all tenant data for support
- Aggregated analytics may include anonymized cross-tenant data

**Enforcement**: Database RLS policies + application-level tenant context validation.

---

### BR-006: Check-In / Check-Out Times

**Rule**: Standard check-in and check-out times apply unless exceptions granted.

**Rationale**: Allows housekeeping staff time to prepare rooms.

**Constraints:**
- Standard check-in time: 2:00 PM (14:00)
- Standard check-out time: 11:00 AM (11:00)
- Early check-in and late check-out subject to availability

**Exceptions:**
- Premium tier members get priority for early check-in
- Long-stay guests (7+ nights) may get flexible times

**Enforcement**: System displays availability, allows staff override for exceptions.

---

### BR-007: Review Eligibility

**Rule**: Only verified guests who completed stays may submit reviews.

**Rationale**: Ensures review authenticity and prevents fake reviews.

**Constraints:**
- Booking must be completed (guest checked out)
- Only one review per booking
- Reviews must be submitted within 30 days of check-out

**Exceptions:**
- None (strict policy for review authenticity)

**Enforcement**: System validates booking status and review history before allowing submission.

---

### BR-008: Pricing Rules

**Rule**: Hostel managers can configure pricing within platform constraints.

**Rationale**: Allows flexibility while preventing abuse.

**Constraints:**
- Base price must be positive number
- Maximum price: VND 10,000,000 per night
- Seasonal pricing rules cannot overlap
- Special event pricing overrides seasonal pricing
- Weekend pricing applies to Friday/Saturday nights

**Exceptions:**
- Platform administrators can override pricing caps for enterprise tenants

**Enforcement**: System validates pricing configuration before saving.

---

### BR-009: Subscription Tier Limits

**Rule**: Each subscription tier has defined limits for properties and beds.

**Rationale**: Tiered pricing model for sustainable revenue.

**Constraints:**
- Free tier: 1 property, 50 beds maximum
- Pro tier: 5 properties, 250 beds maximum
- Enterprise tier: Unlimited properties and beds

**Exceptions:**
- Overages allowed with additional fees (pro-rated)
- Enterprise custom limits negotiated per contract

**Enforcement**: System prevents adding properties/beds beyond tier limits.

---

### BR-010: Session Timeout

**Rule**: User sessions expire after period of inactivity.

**Rationale**: Security best practice to prevent unauthorized access.

**Constraints:**
- Customer sessions: 15 minutes inactivity timeout
- Staff sessions: 30 minutes inactivity timeout
- Administrator sessions: 10 minutes inactivity timeout

**Exceptions:**
- "Remember me" option extends customer session to 30 days (re-authentication for sensitive actions)

**Enforcement**: System automatically terminates inactive sessions and redirects to login.

---

### BR-011: Password Requirements

**Rule**: User passwords must meet minimum security requirements.

**Rationale**: Protects user accounts from unauthorized access.

**Constraints:**
- Minimum 8 characters
- Must include at least one letter and one number
- Cannot be common password (e.g., "password123")

**Exceptions:**
- None (strict security policy)

**Enforcement**: System validates at registration and password change.

---

### BR-012: Photo Upload Limits

**Rule**: Property photos have quantity and size limits.

**Rationale**: Controls storage costs and ensures reasonable page load times.

**Constraints:**
- Maximum 20 photos per property
- Maximum 5MB per photo
- Supported formats: JPG, PNG, WEBP
- Photos automatically resized to max 1920x1080

**Exceptions:**
- Enterprise tenants may request higher limits

**Enforcement**: System validates uploads and rejects non-compliant files.

---

### BR-013: Booking Modification Policy

**Rule**: Bookings may be modified subject to availability and time constraints.

**Rationale**: Allows flexibility while protecting hostel inventory.

**Constraints:**
- Date changes allowed up to 24 hours before check-in
- Guest count changes subject to room capacity
- Modifications may result in price adjustment
- Downgrades to cheaper rooms: Price difference credited
- Upgrades to more expensive rooms: Additional payment required

**Exceptions:**
- Force majeure: Modifications allowed without penalty

**Enforcement**: System calculates price difference and processes additional payment or refund.

---

### BR-014: Overbooking Prevention

**Rule**: System must prevent double-booking of beds.

**Rationale**: Bed-level inventory critical for dormitory-style hostels.

**Constraints:**
- Each bed can only be booked for one guest per night
- Availability must be checked before confirmation
- Race conditions prevented through locking mechanisms

**Exceptions:**
- None (absolute requirement)

**Enforcement**: Database constraints + application-level availability checks.

---

### BR-015: Staff Permission Levels

**Rule**: Staff accounts have role-based permissions.

**Rationale**: Principle of least privilege for security.

**Constraints:**
- Manager: Full access to tenant's properties and settings
- Front Desk: Check-in/out, room status, view bookings
- Housekeeping: Room status updates only
- Maintenance: Room status for maintenance issues only

**Exceptions:**
- Staff can be granted additional permissions by manager

**Enforcement**: System enforces permission checks for each action.

---

### BR-016: Email Communication Requirements

**Rule**: System must send emails for specific events.

**Rationale**: Keeps users informed and provides documentation.

**Required Emails:**
- Registration: Verification email
- Booking: Confirmation email with details
- Cancellation: Cancellation confirmation
- Check-in: Reminder 24 hours before
- Check-out: Invoice and receipt
- Review: Thank you for review
- Staff invitation: Account setup link

**Exceptions:**
- Users can opt-out of marketing emails (not transactional)

**Enforcement**: System automatically sends emails via Email Service.

---

### BR-017: Data Retention Policy

**Rule**: User and booking data retained according to defined policy.

**Rationale**: Legal compliance, business needs, privacy requirements.

**Retention Periods:**
- Active user data: Retained while account active
- Booking records: 7 years (tax/audit requirements)
- Cancelled bookings: 2 years
- Guest reviews: Indefinite (unless deleted per user request)
- Deleted user data: Permanently deleted within 30 days

**Exceptions:**
- Legal holds may extend retention periods
- Anonymized data may be retained for analytics

**Enforcement**: Automated data deletion jobs run periodically.

---

### BR-018: Platform Commission

**Rule**: Platform charges commission on each booking.

**Rationale**: Primary revenue source for platform operations.

**Constraints:**
- Commission percentage defined per subscription tier
- Commission calculated on booking total (excluding taxes)
- Commission deducted from payment before hostel payout

**Commission Structure:**
- Free tier: 15% commission
- Pro tier: 10% commission
- Enterprise tier: 5% commission (custom negotiable)

**Exceptions:**
- Promotional periods may have reduced commission

**Enforcement**: System automatically calculates and deducts commission.

---

### BR-019: Review Content Moderation

**Rule**: Reviews must comply with content policy.

**Rationale**: Prevents abusive, spam, or inappropriate content.

**Prohibited Content:**
- Hate speech, discrimination, harassment
- Personal information of others
- Spam or promotional content
- Fake reviews (not based on actual stay)

**Moderation Process:**
- Automatic filters for prohibited words
- Flagged reviews sent for manual review
- Hostel can respond to reviews but not delete them

**Exceptions:**
- Platform administrators can remove reviews violating policy

**Enforcement**: Content filters + manual review process.

---

### BR-020: Daily Report Generation

**Rule**: System automatically generates daily reports for tenants.

**Rationale**: Provides business insights without manual effort.

**Report Contents:**
- Previous day's arrivals and departures
- Occupancy rate
- Revenue summary
- Upcoming check-ins for today

**Schedule:**
- Reports generated at 8:00 AM tenant local time
- Sent via email to manager and designated staff
- Available in dashboard for 90 days

**Exceptions:**
- No data for day: Report indicates no activity

**Enforcement**: Scheduled task generates and emails reports.

---

### BR-021: Tenant Onboarding Approval

**Rule**: New tenant accounts require approval before activation.

**Rationale**: Prevents fraudulent or illegitimate businesses.

**Constraints:**
- Business information verified (name, address, contact)
- Email verified
- First property reviewed for compliance
- Payment method configured for subscription

**Exceptions:**
- Referred tenants expedited through process

**Enforcement**: Platform administrator reviews and approves each new tenant.

---

### BR-022: Failed Login Lockout

**Rule**: Accounts locked after multiple failed login attempts.

**Rationale**: Prevents brute force password attacks.

**Constraints:**
- 5 failed login attempts triggers lockout
- Lockout duration: 30 minutes
- Email notification sent to account owner
- Unlock via email verification link

**Exceptions:**
- Administrator can manually unlock accounts

**Enforcement**: System tracks failed attempts and enforces lockout.

## 5.2 Compliance Requirements

### CR-001: Data Privacy (GDPR)

**Requirement**: System must comply with GDPR for EU users.

**Specific Requirements:**
- Right to access: Users can download all their data
- Right to erasure: Users can request account deletion
- Right to portability: Data export in machine-readable format (JSON)
- Consent management: Explicit consent for data processing
- Data breach notification: Within 72 hours of discovery

**Affected Components:**
- User profile management
- Data storage and retention
- Email communications
- Cookie management

---

### CR-002: Payment Card Industry (PCI DSS)

**Requirement**: System must comply with PCI DSS for payment processing.

**Specific Requirements:**
- No storage of full card numbers (use Stripe tokenization)
- Encrypted transmission of payment data (TLS 1.3)
- Regular security audits (annual)
- Access control to payment data (role-based)
- Secure payment gateway integration (Stripe certified)

**Affected Components:**
- Payment processing module
- Data storage
- API integrations

---

### CR-003: Accessibility (WCAG 2.1)

**Requirement**: System must be accessible to users with disabilities.

**Specific Requirements:**
- WCAG 2.1 Level AA compliance
- Screen reader compatibility (ARIA labels)
- Keyboard navigation support (no mouse required)
- Sufficient color contrast (4.5:1 for text)
- Alternative text for all images
- Forms properly labeled and error announced

**Affected Components:**
- All user interface components
- Content presentation
- Forms and input controls

---

### CR-004: Vietnam Data Localization

**Requirement**: May require data residency within Vietnam.

**Specific Requirements:**
- Vietnam user data stored in Vietnam region (if required by law)
- Data export restrictions monitored
- Cross-border data transfer compliance

**Affected Components:**
- Data storage architecture
- Backup and disaster recovery

## 5.3 Legal and Regulatory Requirements

### LR-001: Terms of Service Acceptance

**Requirement**: Users must accept terms of service before using the system.

**Implementation:**
- Terms displayed during registration
- Checkbox confirmation required
- Version tracking for terms updates
- Re-acceptance required on significant changes

---

### LR-002: Age Verification

**Requirement**: Users must be 18 years or older to create accounts.

**Implementation:**
- Birth date collection during registration
- Age verification before account activation
- Parental consent mechanism not applicable (hostel guests are adults)

---

### LR-003: Tax Compliance

**Requirement**: Platform must comply with Vietnam tax regulations.

**Implementation:**
- VAT (Value Added Tax) applied to booking fees
- Tax invoices generated for transactions
- Tax records retained for 7 years
- Annual tax reporting to Vietnam government

---

### LR-004: Tourism Business License

**Requirement**: Platform must hold valid tourism business license.

**Implementation:**
- License obtained before commercial launch
- License renewed according to Vietnam regulations
- License number displayed on platform footer

## 5.4 Documentation Requirements

### DR-001: User Documentation

**Requirement**: System must provide comprehensive user documentation.

**Documentation Types:**
- User guide for common tasks (search, book, manage bookings)
- FAQ section (50+ common questions)
- Video tutorials for complex features
- Context-sensitive help tooltips
- Vietnamese and English versions

---

### DR-002: Administrator Documentation

**Requirement**: System administrators need operational documentation.

**Documentation Types:**
- System architecture overview
- Deployment procedures
- Troubleshooting guides (100+ common issues)
- Security procedures
- Backup and recovery procedures

---

### DR-003: API Documentation

**Requirement**: External integrations require API documentation (for future partners).

**Documentation Types:**
- API reference (endpoints, parameters, responses)
- Authentication guide (API keys)
- Code examples (TypeScript, Python)
- Rate limiting and quotas
- Changelog for API versions

## 5.5 Training Requirements

### TR-001: End User Training

**Requirement**: Training materials for end users (built into product).

**Training Delivery:**
- Interactive first-time user tutorial
- Video walkthroughs (embedded in dashboard)
- Tooltips and inline help
- Email tips and best practices (weekly)

---

### TR-002: Hostel Manager Training

**Requirement**: Training for hostel managers during onboarding.

**Training Delivery:**
- Onboarding video series (10 modules, 5-10 minutes each)
- PDF handbook downloadable
- Live onboarding webinar (weekly)
- Knowledge base articles (100+ articles)
- Chat support during business hours

---

### TR-003: Staff Training

**Requirement**: Training for hostel staff.

**Training Delivery:**
- Role-specific quick start guides
- Check-in/check-out procedure videos
- Mobile interface walkthrough
- Manager as trainer for new staff

---
*Business rules, compliance, and other requirements complete the comprehensive SRS specification.*
