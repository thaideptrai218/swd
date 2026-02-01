# UC-16: Update Room Bed Status

| Field | Description |
|-------|-------------|
| **Use Case Name** | Update Room Bed Status |
| **Use Case ID** | UC-16 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Hostel Staff updates room and bed status (available, occupied, cleaning, maintenance). |
| **Dependency** | Include: None. Extend: None |
| **Actors** | Primary: Hostel Staff. Secondary: None |
| **Preconditions** | Hostel Staff authenticated |
| **Trigger** | Room status changes during operations |
| **Main Sequence** | 1. Hostel Staff navigates to room management<br>2. System displays room and bed inventory<br>3. Staff selects room or bed to update<br>4. System displays current status<br>5. Staff selects new status<br>6. Staff adds notes if applicable<br>7. Staff saves status change<br>8. System updates room status<br>9. System updates availability for search |
| **Alternative Sequences** | Step 2: If room not found, System displays not found message |
| **Postconditions** | Room status updated. Availability reflected in search results. |
| **Nonfunctional Requirements** | NFR-001 (Status update performance) |
| **Business Requirements** | BR-018 (Room management) |
| **Frequency of Use** | Medium |
| **Priority** | Medium |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
