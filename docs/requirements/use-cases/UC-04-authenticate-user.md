# UC-04: Authenticate User

| Field | Description |
|-------|-------------|
| **Use Case Name** | Authenticate User |
| **Use Case ID** | UC-04 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Registered user signs in with credentials to access account features. |
| **Dependency** | Include: None. Extend: None |
| **Actors** | Primary: Guest. Secondary: None |
| **Preconditions** | User has valid account credentials |
| **Trigger** | User clicks Login / Sign In |
| **Main Sequence** | 1. User navigates to login page<br>2. System displays login form<br>3. User enters credentials (3.1 email, 3.2 password)<br>4. System validates credentials<br>5. System establishes authenticated session<br>6. System redirects to dashboard |
| **Alternative Sequences** | Step 4: If credentials invalid, System displays error and returns to Step 2<br>Step 4: If account not verified, System displays verification required message<br>Step 4: If account locked, System displays locked message with recovery instructions |
| **Postconditions** | User authenticated and granted access to account features |
| **Nonfunctional Requirements** | NFR-004 (Data validation), NFR-005 (Security) |
| **Business Requirements** | BR-004 (Authentication) |
| **Frequency of Use** | High |
| **Priority** | High |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
