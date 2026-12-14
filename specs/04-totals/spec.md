# Totals

Depends on: 02-transactions

**REQ-034** | EXPLICIT
The application shows all-time total income, total expenses and remaining balance.
- Acceptance criteria:
  - Total income is the sum of all income transactions.
  - Total expenses is the sum of all expense transactions.
  - Remaining balance is total income minus total expenses.

**REQ-035** | EXPLICIT
A negative remaining balance is shown as negative.
- Acceptance criteria:
  - When total expenses exceed total income, the balance is displayed as a negative amount.

**REQ-036** | EXPLICIT
The user can select a calendar month and see total income, total expenses and remaining balance for that month.
- Acceptance criteria:
  - Selecting a month shows totals computed only from transactions dated in that month.
  - The monthly balance is the month's income minus the month's expenses.

**REQ-037** | EXPLICIT
Totals are not affected by search or filters.
- Acceptance criteria:
  - Applying or changing a search or filter does not change the displayed totals.

**REQ-038** | INFERRED
Totals reflect the current transactions after any add, edit or delete.
- Acceptance criteria:
  - After adding a transaction, the totals include it.
  - After editing a transaction's amount, date or type, the totals reflect the change.
  - After deleting a transaction, the totals no longer include it.
