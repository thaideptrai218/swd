# UC-01: Search Hostels

| Field | Description |
|-------|-------------|
| **Use Case Name** | Search Hostels |
| **Use Case ID** | UC-01 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Guest searches for available hostels using location, dates, and filters. System returns matching results with availability and pricing. |
| **Dependency** | Include: None. Extend: None |
| **Actors** | Primary: Guest. Secondary: None |
| **Preconditions** | Guest accesses the platform search interface |
| **Trigger** | Guest enters search criteria and clicks search |
| **Main Sequence** | 1. Guest enters search criteria (1.1 location, 1.2 check-in date, 1.3 check-out date, 1.4 guest count, 1.5 optional filters)<br>2. System validates search criteria<br>3. System retrieves available hostels<br>4. System sorts results by relevance<br>5. System displays search results with availability and pricing |
| **Alternative Sequences** | Step 2: If criteria invalid, System displays error and returns to Step 1<br>Step 3: If no hostels match, System displays no results message and suggests alternatives<br>Step 5: Guest refines search and returns to Step 1 |
| **Postconditions** | Guest views list of available hostels matching search criteria |
| **Nonfunctional Requirements** | NFR-001 (Search within 3 seconds), NFR-002 (1000+ concurrent users) |
| **Business Requirements** | BR-001 (Search validation), BR-002 (Results display) |
| **Frequency of Use** | High |
| **Priority** | High |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
