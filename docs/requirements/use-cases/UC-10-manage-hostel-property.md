# UC-10: Manage Hostel Property

| Field | Description |
|-------|-------------|
| **Use Case Name** | Manage Hostel Property |
| **Use Case ID** | UC-10 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Hostel Manager creates and updates hostel property information including description, photos, and amenities. |
| **Dependency** | Include: None. Extend: None |
| **Actors** | Primary: Hostel Manager. Secondary: None |
| **Preconditions** | Hostel Manager authenticated. Manager has access to property. |
| **Trigger** | Hostel Manager navigates to Property Management |
| **Main Sequence** | 1. Hostel Manager selects property to manage<br>2. System displays property details form<br>3. Hostel Manager updates property information (3.1 name, 3.2 description, 3.3 contact)<br>4. Hostel Manager uploads or updates photos<br>5. Hostel Manager selects amenities<br>6. Hostel Manager updates location information<br>7. Hostel Manager saves changes<br>8. System validates property data<br>9. System updates property information |
| **Alternative Sequences** | Step 1: If property not found, System displays not found message<br>Step 8: If validation fails, System displays error and returns to Step 2<br>Step 8: If photo format invalid, System displays format error |
| **Postconditions** | Property information updated. Changes visible to customers. |
| **Nonfunctional Requirements** | NFR-002 (Response time) |
| **Business Requirements** | BR-012 (Property information) |
| **Frequency of Use** | High |
| **Priority** | High |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
