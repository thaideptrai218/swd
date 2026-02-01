# UC-09: Submit Hostel Review

| Field | Description |
|-------|-------------|
| **Use Case Name** | Submit Hostel Review |
| **Use Case ID** | UC-09 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Registered customer submits review and rating for a completed booking. |
| **Dependency** | Include: None. Extend: UC-05 |
| **Actors** | Primary: Registered Customer. Secondary: None |
| **Preconditions** | Customer authenticated. Booking completed and checked out. No prior review for this booking. |
| **Trigger** | Customer clicks Write Review from booking history |
| **Main Sequence** | 1. Customer selects completed booking<br>2. System displays review form<br>3. Customer provides ratings (3.1 overall, 3.2 categories)<br>4. Customer writes review text<br>5. Customer uploads photos (optional)<br>6. Customer submits review<br>7. System validates review content<br>8. System publishes review to hostel page |
| **Alternative Sequences** | Step 7: If prohibited content, System rejects and displays content policy message<br>Step 7: If booking not verified, System displays unable to review message |
| **Postconditions** | Review published and visible on hostel page. Rating calculated and updated. |
| **Nonfunctional Requirements** | NFR-006 (Content moderation) |
| **Business Requirements** | BR-011 (Review policy) |
| **Frequency of Use** | Medium |
| **Priority** | Medium |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
