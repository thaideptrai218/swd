# UC-11: Configure Hostel Room Pricing

| Field | Description |
|-------|-------------|
| **Use Case Name** | Configure Hostel Room Pricing |
| **Use Case ID** | UC-11 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Hostel Manager sets and updates pricing for room types including base rates and seasonal adjustments. |
| **Dependency** | Include: None. Extend: UC-10 |
| **Actors** | Primary: Hostel Manager. Secondary: None |
| **Preconditions** | Hostel Manager authenticated. Room types defined. |
| **Trigger** | Hostel Manager navigates to Pricing Configuration |
| **Main Sequence** | 1. Hostel Manager selects property<br>2. System displays pricing configuration page<br>3. Hostel Manager selects room type<br>4. Hostel Manager sets base price<br>5. Hostel Manager configures seasonal pricing<br>6. Hostel Manager sets weekend adjustments<br>7. Hostel Manager configures special event pricing<br>8. Hostel Manager saves configuration<br>9. System validates pricing data<br>10. System updates pricing rules |
| **Alternative Sequences** | Step 9: If pricing invalid (zero or negative), System displays error and returns to Step 4<br>Step 9: If pricing rules conflict, System displays conflict message |
| **Postconditions** | Pricing configured and applied to bookings. |
| **Nonfunctional Requirements** | NFR-001 (Pricing performance) |
| **Business Requirements** | BR-013 (Pricing rules) |
| **Frequency of Use** | High |
| **Priority** | High |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
