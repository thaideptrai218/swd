# UC-07: View Customer Booking History

| Field | Description |
|-------|-------------|
| **Use Case Name** | View Customer Booking History |
| **Use Case ID** | UC-07 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Registered customer views all past and upcoming bookings with status and details. |
| **Dependency** | Include: None. Extend: None |
| **Actors** | Primary: Registered Customer. Secondary: None |
| **Preconditions** | Customer authenticated |
| **Trigger** | Customer navigates to My Bookings |
| **Main Sequence** | 1. Customer navigates to booking history page<br>2. System retrieves customer bookings<br>3. System sorts bookings by date<br>4. System displays booking list with status<br>5. Customer selects booking to view details<br>6. System displays full booking details |
| **Alternative Sequences** | Step 2: If no bookings found, System displays no bookings message |
| **Postconditions** | Customer views complete booking history |
| **Nonfunctional Requirements** | NFR-002 (Response time) |
| **Business Requirements** | BR-009 (Booking history) |
| **Frequency of Use** | Medium |
| **Priority** | Medium |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
