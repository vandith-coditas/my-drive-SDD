# Tasks: Totals

## T-04-1 All-time totals
- Covers: REQ-034, REQ-035
- Depends on: T-02-1, T-00-3
- Description: Calculate total income (sum of income transactions), total expenses (sum of expense transactions) and remaining balance (income minus expenses). Show a negative balance as a negative amount.
- Implementation:
  - Backend: `GET /api/totals` with no `month` returns `{income, expenses, balance}` as decimal strings, using `SUM(amount_cents)` grouped by type in the database, and balance as income minus expenses in cents. Values are not paged or filtered.
  - Frontend: negative balance is shown with a minus sign (the string from the API starts with `-`).
  - Tests: balance below zero returns a negative string, empty database returns `0.00` for all three.
- Done when: totals match the transactions and a balance below zero is shown as negative.

## T-04-2 Selected-month totals
- Covers: REQ-036
- Depends on: T-04-1, T-00-4
- Description: Let the user choose a calendar month and show income, expenses and balance computed only from transactions dated in that month.
- Implementation:
  - Backend: `GET /api/totals?month=YYYY-MM` restricts the sums to `date >= first day` and `date < first day of next month`. An invalid month returns 422.
  - Frontend: month picker defaulting to the current month; all-time totals stay visible alongside it.
  - Tests: a transaction dated on the last day of the previous month and on the first day of the next month is excluded.
- Done when: a transaction in another month never affects the chosen month's totals.

## T-04-3 Totals ignore search and filters
- Covers: REQ-037
- Depends on: T-04-1, T-03-4
- Description: Totals are computed from all transactions, not from the currently listed ones.
- Implementation:
  - Backend: the totals endpoint accepts no search or filter parameters.
  - Frontend: totals use their own query, independent of the history's query state.
  - Tests: changing history search or filters does not trigger a different totals request or value.
- Done when: changing search or filters leaves the displayed totals unchanged.

## T-04-4 Totals update after changes
- Covers: REQ-038
- Depends on: T-04-1, T-02-3, T-02-4
- Description: After any add, edit (amount, date or type) or delete, the all-time and selected-month totals reflect the change without a restart.
- Implementation:
  - Frontend: use TanStack Query. After any create, update or delete of a transaction, invalidate the `totals`, `budgets` and `summary` queries so they refetch.
  - Tests: component tests that add, edit and delete a transaction and observe updated totals without a reload.
- Done when: each of add, edit and delete is reflected in the totals right away.
