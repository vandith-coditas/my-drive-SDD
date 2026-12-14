# Tasks: Budgets

## T-05-1 Budget amount validation
- Covers: REQ-042
- Depends on: T-00-3
- Description: Accept only budget amounts greater than zero with at most 2 decimal places, using the same rules as transaction amounts.
- Implementation:
  - Backend: budget amounts parsed with `parse_amount` (greater than 0, at most 2 decimals), stored in cents.
  - Frontend: same client-side validation as transaction amounts.
  - Tests: `0`, `-1`, `10.999` rejected; `0.01`, `100`, `100.50` accepted.
- Done when: 0, negative and more-than-2-decimal amounts are rejected, and 0.01, 100 and 100.50 are accepted.

## T-05-2 Set category and overall budgets
- Covers: REQ-039, REQ-040, REQ-041
- Depends on: T-05-1, T-01-1
- Description: Allow one budget per category and one overall budget. They are independent: no rule ties their amounts together and either can exist without the other.
- Implementation:
  - Backend: `PUT /api/budgets/overall` and `PUT /api/budgets/categories/{category_id}` with `{amount}` (create or change). `DELETE` on the same paths removes the budget. A category budget for an unknown category returns 404. No rule compares the category budgets with the overall budget.
  - Frontend: budget screen with one overall budget and a budget per category (any category, the specs do not restrict it to expense-only categories since categories are shared).
  - Tests: category budgets totalling more than the overall budget accepted; each kind saved alone.
- Done when: category budgets totalling more than the overall budget are accepted, and each kind can be saved alone.

## T-05-3 Budget start, edit and delete over time
- Covers: REQ-043, REQ-044, REQ-045, REQ-061
- Depends on: T-05-2, T-00-4
- Description: A budget applies to every month until changed. Keep the amount that applied to each month: creating a budget starts from the current month, editing applies from the current month onward with earlier months keeping their old amount, and deleting stops tracking from the current month onward.
- Implementation:
  - Backend: `budget_versions` table with `scope_key` (`'overall'` or `'cat:<id>'`), `category_id` (nullable, foreign key), `effective_from` (`DATE`, first day of a month, enforced by a check constraint), `amount_cents` (`BIGINT`, nullable; null means no budget from that month). Unique on (`scope_key`, `effective_from`); `scope_key` is used instead of a nullable `category_id` in the key because PostgreSQL unique constraints treat NULLs as distinct (unless `NULLS NOT DISTINCT`, which needs PostgreSQL 15 or later). The upsert uses `INSERT ... ON CONFLICT (scope_key, effective_from) DO UPDATE`.
  - Rule for a month M: use the version with the latest `effective_from <= M`; if none exists or its amount is null, there is no budget for M.
  - Create or edit: upsert a version with `effective_from` = the first day of the current month. Earlier versions are not touched, so past months keep their amounts and a new budget does not apply to earlier months.
  - Delete: upsert a version with `amount_cents` = null for the current month.
  - Tests: budget 100 created in month A, edited to 150 in month B: month A still 100, month B 150; deleted in month C: month C and later show no budget, months before it keep theirs; new budget absent from earlier months.
- Done when: past months keep their amounts after an edit, and a new budget does not appear in earlier months.

## T-05-4 Spending calculation
- Covers: REQ-050, REQ-051, REQ-052
- Depends on: T-02-1, T-00-4
- Description: For a month, a category budget counts only expenses of that category dated in that month. The overall budget counts all expenses in that month, including uncategorized ones. Income never counts. A future-dated expense counts toward the month of its date.
- Implementation:
  - Backend: `app/budgets/spending.py` returns spent cents for (scope, month): category scope sums `type = 'expense'` and `category_id = X` and the date inside the month; overall scope sums all `type = 'expense'` in the month including `category_id IS NULL`. Income is never summed. The month comes from the transaction's own date, so future-dated expenses fall into their own month.
  - Tests: income in the budgeted category not counted; other category not counted for a category budget but counted for the overall budget; uncategorized counted for the overall budget only; next-month expense not in this month.
- Done when: each example in REQ-050, REQ-051 and REQ-052 gives the stated result.

## T-05-5 Tracking figures
- Covers: REQ-046, REQ-047
- Depends on: T-05-3, T-05-4
- Description: For each budget and month, show amount spent, amount remaining (budget minus spent, negative when exceeded) and percentage used (spent divided by budget).
- Implementation:
  - Backend: `GET /api/budgets?month=YYYY-MM` (default the current month) returns for the overall budget and each category that has a budget in that month: `budget`, `spent`, `remaining` (`budget - spent`, negative when exceeded), `percent_used`, plus the `exceeded` and `warning` flags from T-05-6. Money values are decimal strings.
  - Percent display: `percent_used` is calculated from integer cents and truncated (not rounded) to 1 decimal place, so a displayed value never overstates use. The specs do not define the display rounding; confirm if different rounding is wanted.
  - Frontend: budget list for the selected month showing spent, remaining and percentage for each budget.
  - Tests: budget 200 with 150 spent returns 150.00, 50.00, 75%; with 250 spent returns -50.00 remaining and 125%.
- Done when: a budget of 200 with 150 spent shows 150, 50 and 75%, and with 250 spent shows -50 remaining and 125%.

## T-05-6 Warning and exceeded states
- Covers: REQ-048, REQ-049
- Depends on: T-05-5
- Description: Flag a budget as exceeded when spent is greater than the budget. Show a warning when 80% or more is used and the budget is not exceeded. Exactly 100% shows the warning, not the exceeded flag.
- Implementation:
  - Backend: calculate the flags with integer math, not with the rounded percentage. `exceeded = spent > budget`. `warning = spent * 100 >= budget * 80 and not exceeded`.
  - Frontend: show the exceeded flag and the warning as distinct states on each budget.
  - Tests: budget 200 (20000 cents): 15999 gives none, 16000 and 20000 give warning, 20001 gives exceeded and no warning.
- Done when: with a budget of 200, 159.99 shows nothing, 160 and 200 show the warning, and 200.01 shows exceeded.

## T-05-7 Tracking updates after changes
- Covers: REQ-053
- Depends on: T-05-5, T-05-6, T-02-3, T-02-4
- Description: After any add, edit (amount, date, type or category) or delete of an expense, recalculate spent, remaining, percentage and the flags for the affected budgets and months.
- Implementation:
  - Frontend: transaction create, update and delete invalidate the `budgets` queries (same mechanism as T-04-4). Category changes on a transaction also invalidate them.
  - Backend: nothing is cached; figures are calculated on each request from the transactions, so they are always current.
  - Tests: component and API tests that add, edit (amount, date, type, category) and delete an expense and check the figures and states change immediately.
- Done when: each such change is reflected in the budget figures and states right away.
