# Transactions

Depends on: 01-categories (optional category on a transaction)

**REQ-001** | EXPLICIT
The user can add a transaction consisting of a type (income or expense), an amount and a date.
- Acceptance criteria:
  - Given a type, a valid amount and a date, the transaction is saved and appears in the transaction history.
  - The saved transaction shows the same type, amount and date that were entered.

**REQ-002** | EXPLICIT
The user cannot save a transaction that is missing its type, amount or date.
- Acceptance criteria:
  - Saving without a type is rejected and no transaction is created.
  - Saving without an amount is rejected and no transaction is created.
  - Saving without a date is rejected and no transaction is created.

**REQ-003** | EXPLICIT
A transaction can have an optional description of any length.
- Acceptance criteria:
  - A transaction can be saved with an empty description.
  - A transaction can be saved with a description, and it is shown exactly as entered.
  - No maximum length is enforced on the description.

**REQ-004** | EXPLICIT
A transaction amount must be greater than zero and have at most 2 decimal places.
- Acceptance criteria:
  - An amount of 0 is rejected.
  - A negative amount is rejected.
  - An amount with more than 2 decimal places (e.g. 10.999) is rejected.
  - Amounts such as 0.01, 10, 10.5 and 10.55 are accepted.

**REQ-006** | EXPLICIT
When adding a transaction, the date defaults to today, and any past or future date can be entered.
- Acceptance criteria:
  - A new transaction's date is pre-set to the current date.
  - A past date can be saved.
  - A future date can be saved.

**REQ-007** | EXPLICIT
The user can edit every field of an existing transaction, including its type.
- Acceptance criteria:
  - Changing the amount, date, description, category or type of a transaction and saving shows the new values in the history.
  - Changing the type from income to expense (or the reverse) is accepted.
  - An edited transaction is subject to the same validation as a new one (REQ-002, REQ-004).

**REQ-008** | EXPLICIT
The user must confirm before a transaction is deleted.
- Acceptance criteria:
  - Requesting deletion asks the user to confirm.
  - Confirming removes the transaction from the history.
  - Declining leaves the transaction unchanged.

**REQ-009** | EXPLICIT
A deleted transaction is permanently removed and cannot be recovered or undone.
- Acceptance criteria:
  - After confirmed deletion, the transaction does not appear in the history, search, filters, totals, budgets or summaries.
  - No option to undo or restore a deleted transaction is available.
