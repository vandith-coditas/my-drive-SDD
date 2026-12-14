# Tasks: Totals

## T-04-1 All-time totals
- Covers: REQ-034, REQ-035
- Depends on: T-02-1, T-00-3
- Description: Calculate total income (sum of income transactions), total expenses (sum of expense transactions) and remaining balance (income minus expenses). Show a negative balance as a negative amount.
- Done when: totals match the transactions and a balance below zero is shown as negative.

## T-04-2 Selected-month totals
- Covers: REQ-036
- Depends on: T-04-1, T-00-4
- Description: Let the user choose a calendar month and show income, expenses and balance computed only from transactions dated in that month.
- Done when: a transaction in another month never affects the chosen month's totals.

## T-04-3 Totals ignore search and filters
- Covers: REQ-037
- Depends on: T-04-1, T-03-4
- Description: Totals are computed from all transactions, not from the currently listed ones.
- Done when: changing search or filters leaves the displayed totals unchanged.

## T-04-4 Totals update after changes
- Covers: REQ-038
- Depends on: T-04-1, T-02-3, T-02-4
- Description: After any add, edit (amount, date or type) or delete, the all-time and selected-month totals reflect the change without a restart.
- Done when: each of add, edit and delete is reflected in the totals right away.
