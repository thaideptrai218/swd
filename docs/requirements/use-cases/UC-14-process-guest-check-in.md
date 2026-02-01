# UC-14: Process Guest Check-In

| Field | Description |
|-------|-------------|
| **Use Case Name** | Process Guest Check-In |
| **Use Case ID** | UC-14 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Hostel Staff processes guest check-in by verifying booking and assigning room. |
| **Dependency** | Include: UC-16. Extend: None |
| **Actors** | Primary: Hostel Staff. Secondary: Email Service, SMS Service |
| **Preconditions** | Hostel Staff authenticated. Booking exists and confirmed. |
| **Trigger** | Guest arrives for check-in |
| **Main Sequence** | 1. Hostel Staff navigates to check-in page<br>2. Staff enters booking reference or guest name<br>3. System retrieves booking details<br>4. System displays booking information<br>5. Staff verifies guest identity<br>6. Staff collects outstanding payments<br>7. Include: Update Room Status (UC-16)<br>8. System records check-in timestamp<br>9. System assigns specific bed or room<br>10. System sends confirmation via Email Service and SMS Service |
| **Alternative Sequences** | Step 3: If booking not found, System displays not found message<br>Step 3: If already checked in, System displays already checked in message<br>Step 5: If identity verification fails, System displays error and prevents check-in |
| **Postconditions** | Guest checked in. Room assigned. Booking status updated. Guest notified. |
| **Nonfunctional Requirements** | NFR-001 (Check-in performance) |
| **Business Requirements** | BR-016 (Check-in process) |
| **Frequency of Use** | High |
| **Priority** | High |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
