# UC-03: Register Customer Account

| Field | Description |
|-------|-------------|
| **Use Case Name** | Register Customer Account |
| **Use Case ID** | UC-03 |
| **Created By** | Requirements Analyst |
| **Created Date** | 2026-02-01 |
| **Last Updated By** | Requirements Analyst |
| **Last Updated Date** | 2026-02-01 |
| **Summary** | Guest creates a new account by providing personal information and setting credentials. |
| **Dependency** | Include: None. Extend: None |
| **Actors** | Primary: Guest. Secondary: Email Service |
| **Preconditions** | Guest does not have an existing account |
| **Trigger** | Guest clicks Sign Up / Register |
| **Main Sequence** | 1. Guest navigates to registration page<br>2. System displays registration form<br>3. Guest enters information (3.1 email, 3.2 password, 3.3 confirm password, 3.4 name, 3.5 phone)<br>4. System validates input<br>5. System creates account<br>6. System sends verification email via Email Service<br>7. System displays registration success message |
| **Alternative Sequences** | Step 4: If email already registered, System displays error and suggests login<br>Step 4: If passwords do not match, System displays error and returns to Step 3<br>Step 4: If validation fails, System displays specific errors |
| **Postconditions** | Guest account created. Verification email sent. |
| **Nonfunctional Requirements** | NFR-004 (Data validation), NFR-005 (Security) |
| **Business Requirements** | BR-003 (Account creation) |
| **Frequency of Use** | Medium |
| **Priority** | Medium |
| **Outstanding Questions** | None |

---

*This use case specification follows COMET black box modeling principles.*
