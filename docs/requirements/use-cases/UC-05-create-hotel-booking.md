# UC-05: Create Hotel Booking

| Field | Description |
|-------|-------------|
| **Use Case Name** | Create Hotel Booking |
| **Use Case ID** | UC-05 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Registered customer creates a new booking by selecting hostel, dates, room type, and providing guest details. |
| **Dependency** | Include: UC-06. Extend: None |
| **Actors** | Primary: Registered Customer. Secondary: Email Service |
| **Preconditions** | Customer authenticated. Selected hostel available for chosen dates. |
| **Trigger** | Customer clicks Book Now on hostel details page |
| **Main Sequence** | 1. Customer selects hostel and dates (1.1 check-in, 1.2 check-out, 1.3 room type, 1.4 guests)<br>2. System displays booking summary with pricing<br>3. Customer enters guest details<br>4. Customer reviews and confirms booking<br>5. Include: Process Payment (UC-06)<br>6. System creates booking reservation<br>7. System sends confirmation via Email Service<br>8. System displays confirmation with reference |
| **Alternative Sequences** | Step 2: If no availability, System displays unavailable message and suggests alternatives<br>Step 5: If payment fails, System cancels booking and displays error |
| **Postconditions** | Booking created and confirmed. Customer receives confirmation email. Hostel inventory updated. |
| **Nonfunctional Requirements** | NFR-001 (Booking performance), NFR-003 (Payment reliability) |
| **Business Requirements** | BR-006 (Booking rules), BR-007 (Inventory management) |
| **Frequency of Use** | High |
| **Priority** | High |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
