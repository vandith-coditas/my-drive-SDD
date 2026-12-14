# Shared Rules

Depends on: None

**REQ-005** | EXPLICIT
All amounts in the application use a single currency, with no currency selection or conversion.
- Acceptance criteria:
  - No transaction or budget has a currency choice.
  - All totals are plain sums of the entered amounts.

**REQ-010** | EXPLICIT
Transactions, categories and budgets persist between visits.
- Acceptance criteria:
  - Data added in one visit is present when the application is opened again.

**REQ-011** | EXPLICIT
The application serves a single user and requires no login.
- Acceptance criteria:
  - All features are available without any sign-in or account creation.
