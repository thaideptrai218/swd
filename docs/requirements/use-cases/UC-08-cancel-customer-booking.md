# UC-08: Cancel Customer Booking

| Field | Description |
|-------|-------------|
| **Use Case Name** | Cancel Customer Booking |
| **Use Case ID** | UC-08 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Registered customer cancels an existing booking subject to cancellation policy. |
| **Dependency** | Include: UC-07. Extend: None |
| **Actors** | Primary: Registered Customer. Secondary: Email Service |
| **Preconditions** | Customer authenticated. Booking exists. Cancellation within policy terms. |
| **Trigger** | Customer selects booking and clicks Cancel |
| **Main Sequence** | 1. Include: View Booking History (UC-07)<br>2. Customer selects booking to cancel<br>3. System displays cancellation policy and refund details<br>4. Customer confirms cancellation<br>5. System validates cancellation eligibility<br>6. System cancels booking<br>7. System releases inventory<br>8. System processes refund if applicable<br>9. System sends confirmation via Email Service |
| **Alternative Sequences** | Step 5: If non-refundable per policy, System displays non-refundable message<br>Step 5: If past deadline, System displays deadline passed message<br>Step 5: If already checked in, System displays unable to cancel message |
| **Postconditions** | Booking cancelled. Inventory released. Refund processed if applicable. Customer notified. |
| **Nonfunctional Requirements** | NFR-001 (Cancellation performance) |
| **Business Requirements** | BR-007 (Inventory), BR-010 (Cancellation policy) |
| **Frequency of Use** | Medium |
| **Priority** | Medium |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
