# UC-15: Process Guest Check-Out

| Field | Description |
|-------|-------------|
| **Use Case Name** | Process Guest Check-Out |
| **Use Case ID** | UC-15 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Hostel Staff processes guest check-out, releases room, and handles final billing. |
| **Dependency** | Include: UC-16. Extend: None |
| **Actors** | Primary: Hostel Staff. Secondary: Email Service |
| **Preconditions** | Hostel Staff authenticated. Guest checked in. |
| **Trigger** | Guest requests check-out |
| **Main Sequence** | 1. Hostel Staff navigates to check-out page<br>2. Staff enters booking reference or guest name<br>3. System retrieves booking details<br>4. System displays booking and charges<br>5. Staff confirms room inspection<br>6. Staff processes additional charges<br>7. Include: Update Room Status (UC-16)<br>8. System records check-out timestamp<br>9. System releases room assignment<br>10. System processes final payment or refund<br>11. System sends invoice via Email Service |
| **Alternative Sequences** | Step 3: If booking not found, System displays not found message<br>Step 3: If already checked out, System displays already checked out message<br>Step 10: If additional payment required, System redirects to payment |
| **Postconditions** | Guest checked out. Room released and marked for cleaning. Invoice generated and sent. |
| **Nonfunctional Requirements** | NFR-001 (Check-out performance) |
| **Business Requirements** | BR-017 (Check-out process) |
| **Frequency of Use** | High |
| **Priority** | High |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
