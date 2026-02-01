# 3. Functional Requirements

## 3.1 Screen Flows

### Guest User Flow
1. **Home Screen** → Search Hostels (UC-01)
2. **Search Results** → View list of available hostels with filtering
3. **Hostel Details** → View comprehensive hostel information (UC-02)
4. **Booking Form** → Create Booking (UC-05) → [If not authenticated: Login/Register]
5. **Payment** → Process Payment (UC-06)
6. **Confirmation** → Booking confirmation displayed

### Registered Customer Flow
1. **Dashboard** → View personalized recommendations and upcoming bookings
2. **Search** → Search Hostels (UC-01)
3. **Booking History** → View Booking History (UC-07)
4. **Booking Details** → View details, Cancel Booking (UC-08), Submit Review (UC-09)
5. **Profile** → Manage personal information and preferences

### Hostel Manager Flow
1. **Dashboard** → Overview of bookings, occupancy, revenue
2. **Property Management** → Manage Property (UC-10)
3. **Pricing Configuration** → Configure Pricing (UC-11)
4. **Booking Management** → View and manage incoming bookings
5. **Reports** → View Booking Reports (UC-12)
6. **Staff Management** → Manage Staff Accounts (UC-13)

### Hostel Staff Flow
1. **Dashboard** → Today's arrivals and departures
2. **Check-In** → Process Check-In (UC-14)
3. **Check-Out** → Process Check-Out (UC-15)
4. **Room Management** → Update Room Status (UC-16)

### Platform Administrator Flow
1. **Dashboard** → Platform overview with key metrics
2. **Tenant Management** → Onboard Tenant (UC-17)
3. **Subscription Management** → Manage Subscriptions (UC-18)
4. **Analytics** → View Platform Analytics (UC-19)
5. **System Health** → Monitor system performance and issues

## 3.2 Feature Specifications

### FR-001: Hostel Search (UC-01)

**Priority**: High
**Use Case Reference**: UC-01
**Status**: Draft

**Description:**
The system shall allow guests to search for available hostels based on location, dates, and guest count.

**Input:**
- Location: City name, address, or landmark (free text)
- Check-in date: Date picker or text input (format: YYYY-MM-DD)
- Check-out date: Date picker or text input (format: YYYY-MM-DD)
- Number of guests: Numeric input (1-16 guests)
- Optional filters: Price range, amenities, property type, rating

**Processing:**
- System validates input data (dates not in past, check-out after check-in)
- System searches for hostels matching criteria
- System retrieves availability for selected dates
- System sorts results by relevance (default: rating and availability)
- System filters results based on applied filters

**Output:**
- List of matching hostels with: Name, location, price per night, rating, available beds
- Total number of results
- Map view toggle (optional)
- "No results found" message if applicable

**Functional Rules:**
- Check-in date must be today or future date
- Check-out date must be at least one day after check-in
- Search results must display within 3 seconds (NFR-001)
- System must suggest alternative dates if no results found

**Black Box Validation:**
- No database queries mentioned
- No search algorithms specified
- Focus on external behavior only

---

### FR-002: Hostel Details Display (UC-02)

**Priority**: High
**Use Case Reference**: UC-02
**Status**: Draft

**Description:**
The system shall display comprehensive information about a selected hostel.

**Input:**
- Hostel selection from search results or direct link

**Processing:**
- System retrieves hostel details
- System retrieves current pricing for selected dates
- System retrieves guest reviews and ratings

**Output:**
- Property description
- Photo gallery (minimum 5 photos)
- Available amenities list
- Location information with map
- Room types and pricing
- Guest reviews and overall rating
- Book Now button

**Functional Rules:**
- If hostel no longer available, display unavailable message
- Display average rating rounded to 1 decimal
- Reviews sorted by most recent first

---

### FR-003: Customer Account Registration (UC-03)

**Priority**: Medium
**Use Case Reference**: UC-03
**Status**: Draft

**Description:**
The system shall allow guests to create new accounts.

**Input:**
- Email address (valid email format)
- Password (minimum 8 characters, must include letter and number)
- Password confirmation
- Full name
- Phone number (optional)

**Processing:**
- System validates email format
- System validates password requirements
- System confirms passwords match
- System checks email not already registered
- System creates new account
- System sends verification email via Email Service

**Output:**
- Registration confirmation message
- Verification email sent to registered email
- Redirect to login page (if immediate login not supported)

**Functional Rules:**
- Email must be unique across system
- Password minimum 8 characters
- Verification link expires after 24 hours
- Account must be verified before booking

---

### FR-004: User Authentication (UC-04)

**Priority**: High
**Use Case Reference**: UC-04
**Status**: Draft

**Description:**
The system shall authenticate registered users.

**Input:**
- Email address
- Password

**Processing:**
- System validates email format
- System retrieves stored credentials
- System validates password matches
- System creates authenticated session
- System redirects to dashboard

**Output:**
- Success: User authenticated, granted access to account features
- Failure: Error message displayed indicating invalid credentials, account not verified, or account locked

**Functional Rules:**
- Session expires after 15 minutes of inactivity (NFR-S-002)
- Maximum 5 failed login attempts before account lockout
- Locked accounts require email verification to unlock

---

### FR-005: Booking Creation (UC-05)

**Priority**: High
**Use Case Reference**: UC-05
**Status**: Draft

**Description:**
The system shall allow authenticated customers to create hostel bookings.

**Input:**
- Selected hostel
- Check-in and check-out dates
- Room type selection
- Number of guests
- Guest details (name, email, phone, special requests)

**Processing:**
- System validates availability for selected dates
- System calculates total price
- System displays booking summary
- System collects guest information
- System processes payment via Stripe Payment System (UC-06)
- System creates booking reservation
- System sends confirmation email via Email Service

**Output:**
- Booking confirmation with unique reference number
- Confirmation email sent to customer email
- Booking details displayed

**Functional Rules:**
- Check-in must be within 12 months of booking date
- Maximum stay length: 30 nights
- Special requests limited to 500 characters
- Booking must be paid to be confirmed

---

### FR-006: Payment Processing (UC-06)

**Priority**: High
**Use Case Reference**: UC-06
**Status**: Draft

**Description:**
The system shall process payments for bookings through Stripe.

**Input:**
- Payment card details (entered via Stripe Elements)
- Billing address (if different from guest address)
- Payment amount

**Processing:**
- System displays secure payment form (Stripe Elements)
- System submits payment authorization to Stripe Payment System
- Stripe Payment System processes payment
- System receives payment result
- System records transaction
- System updates booking status

**Output:**
- Payment success: Booking confirmed
- Payment failure: Error message, option to retry

**Functional Rules:**
- System never stores raw card data (PCI DSS compliance)
- Payment authorization required before confirmation
- System supports card, Apple Pay, Google Pay
- Failed payments allow up to 3 retry attempts

---

### FR-007: Booking History Display (UC-07)

**Priority**: Medium
**Use Case Reference**: UC-07
**Status**: Draft

**Description:**
The system shall display customer's booking history.

**Input:**
- Customer authentication (required)

**Processing:**
- System retrieves all customer bookings
- System sorts by check-in date (upcoming first)
- System categorizes by status (upcoming, completed, cancelled)

**Output:**
- List of bookings with: Hostel name, dates, status, total price
- Booking count for each category
- "No bookings found" message if applicable

**Functional Rules:**
- Only authenticated users can view booking history
- Bookings sorted by check-in date descending
- Status badges: Upcoming (blue), Completed (green), Cancelled (red)

---

### FR-008: Booking Cancellation (UC-08)

**Priority**: Medium
**Use Case Reference**: UC-08
**Status**: Draft

**Description:**
The system shall allow customers to cancel bookings subject to cancellation policy.

**Input:**
- Selected booking
- Cancellation confirmation

**Processing:**
- System displays cancellation policy and refund amount
- System confirms cancellation eligibility
- System cancels booking
- System releases inventory
- System processes refund if applicable
- System sends cancellation confirmation via Email Service

**Output:**
- Cancellation confirmation message
- Refund details (if applicable)
- Updated booking status in history

**Functional Rules:**
- Cancellation deadline: 24 hours before check-in for full refund (BR-001)
- Cancellations 12-24 hours before: 50% refund
- Cancellations less than 12 hours before: No refund
- Checked-in bookings cannot be cancelled through self-service

---

### FR-009: Review Submission (UC-09)

**Priority**: Medium
**Use Case Reference**: UC-09
**Status**: Draft

**Description:**
The system shall allow verified customers to submit reviews for completed bookings.

**Input:**
- Completed booking selection
- Overall rating (1-5 stars)
- Category ratings (cleanliness, location, staff, value): 1-5 stars each
- Review text (optional, 10-1000 characters)
- Photos (optional, maximum 5 photos)

**Processing:**
- System validates booking eligibility (completed and checked out)
- System validates review content (no prohibited content)
- System calculates overall rating
- System publishes review to hostel page
- System updates hostel aggregate rating

**Output:**
- Review submission confirmation
- Review visible on hostel page immediately

**Functional Rules:**
- Only one review per booking
- Booking must be completed (checked out) to review
- Prohibited content filtered automatically
- Reviews cannot be edited after submission (contact support for changes)

---

### FR-010: Property Management (UC-10)

**Priority**: High
**Use Case Reference**: UC-10
**Status**: Draft

**Description:**
The system shall allow hostel managers to manage property information.

**Input:**
- Property selection
- Property details: Name, description, contact information
- Photos (upload or update)
- Amenities selection
- Location information

**Processing:**
- System validates input data
- System uploads and processes photos
- System updates property information
- System makes changes visible to customers immediately

**Output:**
- Save confirmation message
- Updated property visible in search results

**Functional Rules:**
- Manager can only manage properties they have access to
- Photos limited to 20 per property
- Supported photo formats: JPG, PNG, WEBP
- Maximum photo size: 5MB per file

---

### FR-011: Pricing Configuration (UC-11)

**Priority**: High
**Use Case Reference**: UC-11
**Status**: Draft

**Description:**
The system shall allow hostel managers to configure pricing for room types.

**Input:**
- Room type selection
- Base price per night
- Seasonal pricing rules (date ranges, multipliers)
- Weekend adjustments (Friday/Saturday pricing)
- Special event pricing (specific dates, flat rate or multiplier)

**Processing:**
- System validates pricing data (positive numbers only)
- System checks for conflicting rules
- System stores pricing configuration
- System applies pricing to search results

**Output:**
- Pricing configuration confirmation
- Pricing applied immediately to new searches

**Functional Rules:**
- Base price must be positive number
- Maximum price: VND 10,000,000 per night
- Seasonal rules cannot overlap for same room type
- Weekend pricing applies to Friday and Saturday nights
- Special event pricing overrides seasonal pricing

---

### FR-012: Booking Reports (UC-12)

**Priority**: High
**Use Case Reference**: UC-12
**Status**: Draft

**Description:**
The system shall provide booking analytics reports for hostel managers.

**Input:**
- Date range selection
- Report type: Occupancy, Revenue, Arrivals, Departures
- Property filter (if multiple properties)

**Processing:**
- System retrieves booking data for selected period
- System calculates statistics based on report type
- System generates report with charts and summary
- System supports export to CSV/PDF

**Output:**
- Report display with charts and tables
- Export options (CSV, PDF)

**Functional Rules:**
- Date range limited to 12 months per report
- Reports available in English and Vietnamese
- Export includes raw data for further analysis

---

### FR-013: Staff Account Management (UC-13)

**Priority**: Medium
**Use Case Reference**: UC-13
**Status**: Draft

**Description:**
The system shall allow hostel managers to create and manage staff accounts.

**Input:**
- Staff information: Name, email, role
- Permission settings

**Processing:**
- System validates email format
- System checks email not already used
- System creates staff account
- System sends invitation email via Email Service
- System assigns permissions based on role

**Output:**
- Account creation confirmation
- Invitation email sent to staff email

**Functional Rules:**
- Staff email must be unique
- Available roles: Manager, Front Desk, Housekeeping, Maintenance
- Manager role has all permissions
- Invitation link expires after 7 days

---

### FR-014: Guest Check-In Processing (UC-14)

**Priority**: High
**Use Case Reference**: UC-14
**Status**: Draft

**Description:**
The system shall allow hostel staff to process guest check-ins.

**Input:**
- Booking reference number or guest name
- Identification verification (manual)

**Processing:**
- System retrieves booking details
- System validates booking is confirmed and not checked in
- System records check-in timestamp
- System assigns specific bed/room
- System updates room status to occupied
- System sends confirmation via Email Service and SMS Service

**Output:**
- Check-in confirmation with room/bed assignment
- Access credentials (if applicable)

**Functional Rules:**
- Booking must be confirmed (paid) to check in
- Check-in time: 2:00 PM (earlier check-in subject to availability)
- System generates unique access code per stay
- Late check-ins (after 10:00 PM) marked in system

---

### FR-015: Guest Check-Out Processing (UC-15)

**Priority**: High
**Use Case Reference**: UC-15
**Status**: Draft

**Description:**
The system shall allow hostel staff to process guest check-outs.

**Input:**
- Booking reference number or guest name
- Room inspection confirmation

**Processing:**
- System retrieves booking details
- System validates guest is checked in
- System calculates any additional charges
- System processes additional payments if required
- System records check-out timestamp
- System releases room assignment
- System updates room status to dirty
- System sends invoice via Email Service

**Output:**
- Check-out confirmation
- Invoice with itemized charges

**Functional Rules:**
- Check-out time: 11:00 AM (late check-out subject to availability)
- Additional charges: minibar, damages, late fees
- Room status changes to dirty for housekeeping

---

### FR-016: Room Status Updates (UC-16)

**Priority**: Medium
**Use Case Reference**: UC-16
**Status**: Draft

**Description:**
The system shall allow hostel staff to update room and bed status.

**Input:**
- Room or bed selection
- New status selection: Available, Occupied, Dirty, Maintenance
- Optional notes

**Processing:**
- System displays current status
- System updates status
- System updates availability for search
- System logs status change with timestamp and user

**Output:**
- Status update confirmation

**Functional Rules:**
- Status changes logged with user attribution
- Maintenance status requires notes
- Dirty status automatically triggers housekeeping queue
- Availability reflects in search within 1 minute

---

### FR-017: Tenant Onboarding (UC-17)

**Priority**: High
**Use Case Reference**: UC-17
**Status**: Draft

**Description:**
The system shall allow platform administrators to onboard new tenants.

**Input:**
- Tenant information: Company name, contact name, email
- Subscription tier selection: Free, Pro, Enterprise
- Tenant settings configuration

**Processing:**
- System validates email format
- System checks email not already registered
- System creates tenant account
- System configures subscription (UC-18)
- System sends welcome email via Email Service

**Output:**
- Tenant account creation confirmation
- Welcome email with setup instructions

**Functional Rules:**
- Company name must be unique
- Email becomes tenant administrator email
- Free tier: 1 property, 50 beds
- Pro tier: 5 properties, 250 beds
- Enterprise tier: Unlimited properties and beds

---

### FR-018: Subscription Management (UC-18)

**Priority**: High
**Use Case Reference**: UC-18
**Status**: Draft

**Description:**
The system shall allow platform administrators to manage tenant subscriptions.

**Input:**
- Tenant selection
- Action: Upgrade, Downgrade, Cancel, Modify Billing
- Confirmation

**Processing:**
- System displays current subscription details
- System calculates prorated charges
- System processes change via Stripe Payment System
- System updates subscription status
- System sends confirmation via Email Service

**Output:**
- Subscription change confirmation
- Updated billing details

**Functional Rules:**
- Upgrades effective immediately
- Downgrades effective at next billing cycle
- Cancellations allow service until period end
- Prorated charges for upgrades

---

### FR-019: Platform Analytics (UC-19)

**Priority**: Medium
**Use Case Reference**: UC-19
**Status**: Draft

**Description:**
The system shall provide platform-wide analytics for administrators.

**Input:**
- Date range selection
- Metrics category selection

**Processing:**
- System retrieves platform data
- System aggregates metrics across all tenants
- System generates charts and trends
- System supports export

**Output:**
- Dashboard with key metrics
- Trend charts and growth indicators

**Functional Rules:**
- Metrics: Tenant count, total bookings, revenue, active users
- Date range limited to 24 months
- Data refreshed every 5 minutes

---

### FR-020: Daily Report Generation (UC-20)

**Priority**: Medium
**Use Case Reference**: UC-20
**Status**: Draft

**Description:**
The system shall automatically generate daily reports for tenants.

**Input:**
- Scheduled trigger (daily at configured time)

**Processing:**
- System identifies active tenants
- For each tenant: Retrieves previous day booking data
- For each tenant: Calculates occupancy and revenue
- For each tenant: Generates daily report
- For each tenant: Sends report via Email Service
- System logs completion

**Output:**
- Daily report email sent to each tenant
- Log of report generation

**Functional Rules:**
- Reports generated at 8:00 AM tenant local time
- Includes: Previous day's arrivals, departures, occupancy, revenue
- Email delivery failures logged and retried up to 3 times

---
*All functional requirements must pass black box compliance validation. No implementation details allowed.*
