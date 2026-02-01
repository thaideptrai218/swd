# UC-20: Generate Daily Tenant Reports

| Field | Description |
|-------|-------------|
| **Use Case Name** | Generate Daily Tenant Reports |
| **Use Case ID** | UC-20 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Scheduled Task generates daily reports for tenants including booking summaries and occupancy data. |
| **Dependency** | Include: None. Extend: None |
| **Actors** | Primary: Scheduled Task. Secondary: Email Service |
| **Preconditions** | System running. Tenant exists. |
| **Trigger** | Scheduled time reached (daily) |
| **Main Sequence** | 1. Scheduled Task triggers at configured time<br>2. System identifies active tenants<br>3. For each tenant: System retrieves previous day booking data<br>4. For each tenant: System calculates occupancy statistics<br>5. For each tenant: System calculates revenue summary<br>6. For each tenant: System generates daily report<br>7. For each tenant: System sends report via Email Service<br>8. System logs report generation completion |
| **Alternative Sequences** | Step 3: If no booking data for tenant, System includes empty report message<br>Step 7: If email delivery fails, System logs error and retries |
| **Postconditions** | Daily reports generated and sent to all tenants. Process logged. |
| **Nonfunctional Requirements** | NFR-007 (Scheduled task reliability) |
| **Business Requirements** | BR-022 (Daily reporting) |
| **Frequency of Use** | Medium (scheduled daily) |
| **Priority** | Medium |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
