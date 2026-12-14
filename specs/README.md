# Specs Index

Each module folder has `spec.md` (functional requirements, no technical content) and `tasks.md` (detailed tasks, each traced to REQ IDs).

Technology: Python with FastAPI (backend) and React (frontend). Technical details are in the `tasks.md` files only; see `00-shared/tasks.md`.

## Modules in build order

| Module | Requirements |
|---|---|
| 00-shared | REQ-005, 010, 011 |
| 01-categories | REQ-012 to 021 |
| 02-transactions | REQ-001 to 004, 006 to 009 |
| 03-history | REQ-022 to 033, 060 |
| 04-totals | REQ-034 to 038 |
| 05-budgets | REQ-039 to 053, 061 |
| 06-monthly-summary | REQ-054 to 059, 062 |

Cross-module rules: REQ-021 (category deletion removes its budget) spans 01-categories and 05-budgets. Budgets and summaries rely on transactions and categories.

## Out of Scope

- Recurring transactions
- Multiple accounts
- Export or import of data
- Attachments or receipts
- Reminders or notifications
