# UC-13: Manage Hostel Staff Accounts

| Field | Description |
|-------|-------------|
| **Use Case Name** | Manage Hostel Staff Accounts |
| **Use Case ID** | UC-13 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Hostel Manager creates, updates, and disables staff accounts with role-based permissions. |
| **Dependency** | Include: None. Extend: None |
| **Actors** | Primary: Hostel Manager. Secondary: Email Service |
| **Preconditions** | Hostel Manager authenticated. Manager has staff management permissions. |
| **Trigger** | Hostel Manager navigates to Staff Management |
| **Main Sequence** | 1. Hostel Manager navigates to staff management page<br>2. System displays staff list<br>3. Hostel Manager clicks Add Staff or selects existing<br>4. Hostel Manager enters staff information<br>5. Hostel Manager assigns permissions<br>6. Hostel Manager saves staff account<br>7. System creates or updates staff account<br>8. System sends invitation email via Email Service |
| **Alternative Sequences** | Step 4: If email already exists, System displays error and suggests updating existing<br>Step 4: If email invalid, System displays validation error |
| **Postconditions** | Staff account created or updated. Invitation email sent. |
| **Nonfunctional Requirements** | NFR-005 (Security) |
| **Business Requirements** | BR-015 (Staff management) |
| **Frequency of Use** | Medium |
| **Priority** | Medium |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
