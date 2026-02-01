# UC-18: Manage Tenant Subscriptions

| Field | Description |
|-------|-------------|
| **Use Case Name** | Manage Tenant Subscriptions |
| **Use Case ID** | UC-18 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Platform Administrator manages tenant subscriptions including upgrades, downgrades, and cancellations. |
| **Dependency** | Include: None. Extend: None |
| **Actors** | Primary: Platform Administrator. Secondary: Stripe Payment System, Email Service |
| **Preconditions** | Platform Administrator authenticated. Tenant exists. |
| **Trigger** | Administrator navigates to subscription management |
| **Main Sequence** | 1. Platform Administrator navigates to subscriptions page<br>2. System displays subscription list<br>3. Administrator selects tenant subscription to manage<br>4. System displays subscription details<br>5. Administrator selects action<br>6. System displays change confirmation with charges<br>7. Administrator confirms change<br>8. System processes subscription change via Stripe Payment System<br>9. System updates subscription status<br>10. System sends confirmation via Email Service |
| **Alternative Sequences** | Step 3: If subscription not found, System displays not found message<br>Step 8: If payment invalid, System requests updated payment information<br>Step 8: If subscription change fails, System displays error |
| **Postconditions** | Subscription updated. Tenant notified. Changes applied to account. |
| **Nonfunctional Requirements** | NFR-003 (Payment reliability) |
| **Business Requirements** | BR-020 (Subscription management) |
| **Frequency of Use** | High |
| **Priority** | High |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
