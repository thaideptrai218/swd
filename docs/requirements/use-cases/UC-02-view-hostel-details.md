# UC-02: View Hostel Details

| Field | Description |
|-------|-------------|
| **Use Case Name** | View Hostel Details |
| **Use Case ID** | UC-02 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Guest views detailed information about a specific hostel including photos, amenities, location, and reviews. |
| **Dependency** | Include: None. Extend: None |
| **Actors** | Primary: Guest. Secondary: None |
| **Preconditions** | Guest has search results or direct hostel link |
| **Trigger** | Guest clicks on a hostel from search results |
| **Main Sequence** | 1. Guest selects hostel from results<br>2. System retrieves hostel details<br>3. System displays hostel information (photos, amenities, description)<br>4. System displays location information<br>5. System displays room types and pricing<br>6. System displays reviews and ratings |
| **Alternative Sequences** | Step 2: If hostel unavailable, System displays unavailable message<br>Step 6: If no reviews, System displays no reviews message |
| **Postconditions** | Guest views comprehensive hostel information |
| **Nonfunctional Requirements** | NFR-002 (Response time) |
| **Business Requirements** | BR-003 (Information display) |
| **Frequency of Use** | High |
| **Priority** | High |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
