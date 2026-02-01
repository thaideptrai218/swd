# UC-12: View Hostel Booking Reports

| Field | Description |
|-------|-------------|
| **Use Case Name** | View Hostel Booking Reports |
| **Use Case ID** | UC-12 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Hostel Manager views booking analytics including occupancy, revenue, and reservation trends. |
| **Dependency** | Include: None. Extend: None |
| **Actors** | Primary: Hostel Manager. Secondary: None |
| **Preconditions** | Hostel Manager authenticated. Booking data available. |
| **Trigger** | Hostel Manager navigates to Reports |
| **Main Sequence** | 1. Hostel Manager navigates to reports page<br>2. System displays report options<br>3. Hostel Manager selects date range<br>4. Hostel Manager selects report type<br>5. Hostel Manager selects property filter if applicable<br>6. System retrieves booking data<br>7. System generates report<br>8. System displays report with charts<br>9. Hostel Manager exports report if desired |
| **Alternative Sequences** | Step 6: If no data for selected period, System displays no data message |
| **Postconditions** | Hostel Manager views booking performance data. |
| **Nonfunctional Requirements** | NFR-002 (Response time) |
| **Business Requirements** | BR-014 (Reporting) |
| **Frequency of Use** | High |
| **Priority** | High |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
