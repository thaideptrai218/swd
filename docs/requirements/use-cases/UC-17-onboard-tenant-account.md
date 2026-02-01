# UC-17: Onboard Tenant Account

| Field | Description |
|-------|-------------|
| **Use Case Name** | Onboard Tenant Account |
| **Use Case ID** | UC-17 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Platform Administrator creates new tenant account and configures initial subscription. |
| **Dependency** | Include: UC-18. Extend: None |
| **Actors** | Primary: Platform Administrator. Secondary: Email Service |
| **Preconditions** | Platform Administrator authenticated |
| **Trigger** | New hostel operator signs up or administrator initiates onboarding |
| **Main Sequence** | 1. Platform Administrator navigates to tenant management<br>2. System displays tenant list<br>3. Administrator clicks Add Tenant<br>4. System displays tenant onboarding form<br>5. Administrator enters tenant information<br>6. Administrator selects subscription tier<br>7. Administrator configures tenant settings<br>8. Administrator saves tenant<br>9. System creates tenant account<br>10. Include: Manage Subscriptions (UC-18)<br>11. System sends welcome email via Email Service |
| **Alternative Sequences** | Step 7: If email already registered, System displays error<br>Step 7: If validation fails, System displays specific errors |
| **Postconditions** | Tenant account created. Subscription configured. Welcome email sent. |
| **Nonfunctional Requirements** | NFR-005 (Security) |
| **Business Requirements** | BR-019 (Tenant onboarding) |
| **Frequency of Use** | High |
| **Priority** | High |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
