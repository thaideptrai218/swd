# UC-06: Process Stripe Payment

| Field | Description |
|-------|-------------|
| **Use Case Name** | Process Stripe Payment |
| **Use Case ID** | UC-06 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Customer pays for booking using payment card. System processes payment via Stripe. |
| **Dependency** | Include: None. Extend: None |
| **Actors** | Primary: Registered Customer. Secondary: Stripe Payment System |
| **Preconditions** | Booking details ready. Customer authenticated. |
| **Trigger** | Customer confirms booking and proceeds to payment |
| **Main Sequence** | 1. System displays payment form<br>2. Customer enters card details or selects saved method<br>3. Customer agrees to payment terms<br>4. System submits payment to Stripe Payment System<br>5. Stripe Payment System processes and returns result<br>6. System records transaction<br>7. System updates booking status |
| **Alternative Sequences** | Step 5: If payment declined, System displays error and allows retry<br>Step 5: If timeout, System displays error and allows retry<br>Step 6: If payment fails, System cancels booking and releases inventory |
| **Postconditions** | Payment processed. Booking marked as paid. Transaction recorded. |
| **Nonfunctional Requirements** | NFR-003 (Payment reliability), NFR-005 (Security) |
| **Business Requirements** | BR-006 (Booking rules), BR-008 (Payment processing) |
| **Frequency of Use** | High |
| **Priority** | High |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
