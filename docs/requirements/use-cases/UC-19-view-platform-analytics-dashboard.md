# UC-19: View Platform Analytics Dashboard

| Field | Description |
|-------|-------------|
| **Use Case Name** | View Platform Analytics Dashboard |
| **Use Case ID** | UC-19 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Platform Administrator views platform-wide metrics including tenant count, bookings, revenue, and growth trends. |
| **Dependency** | Include: None. Extend: None |
| **Actors** | Primary: Platform Administrator. Secondary: None |
| **Preconditions** | Platform Administrator authenticated |
| **Trigger** | Administrator navigates to Platform Analytics |
| **Main Sequence** | 1. Platform Administrator navigates to analytics dashboard<br>2. System displays analytics options<br>3. Administrator selects date range<br>4. Administrator selects metrics category<br>5. System retrieves platform data<br>6. System generates analytics report<br>7. System displays metrics and trends<br>8. Administrator exports report if desired |
| **Alternative Sequences** | Step 5: If insufficient data for selected period, System displays limited data message |
| **Postconditions** | Platform Administrator views platform performance metrics. |
| **Nonfunctional Requirements** | NFR-002 (Response time) |
| **Business Requirements** | BR-021 (Analytics) |
| **Frequency of Use** | Medium |
| **Priority** | Medium |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
