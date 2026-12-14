# Tasks: Budgets

## T-05-1 Budget amount validation
- Covers: REQ-042
- Depends on: T-00-3
- Description: Accept only budget amounts greater than zero with at most 2 decimal places, using the same rules as transaction amounts.
- Done when: 0, negative and more-than-2-decimal amounts are rejected, and 0.01, 100 and 100.50 are accepted.

## T-05-2 Set category and overall budgets
- Covers: REQ-039, REQ-040, REQ-041
- Depends on: T-05-1, T-01-1
- Description: Allow one budget per category and one overall budget. They are independent: no rule ties their amounts together and either can exist without the other.
- Done when: category budgets totalling more than the overall budget are accepted, and each kind can be saved alone.

## T-05-3 Budget start, edit and delete over time
- Covers: REQ-043, REQ-044, REQ-045, REQ-061
- Depends on: T-05-2, T-00-4
- Description: A budget applies to every month until changed. Keep the amount that applied to each month: creating a budget starts from the current month, editing applies from the current month onward with earlier months keeping their old amount, and deleting stops tracking from the current month onward.
- Done when: past months keep their amounts after an edit, and a new budget does not appear in earlier months.

## T-05-4 Spending calculation
- Covers: REQ-050, REQ-051, REQ-052
- Depends on: T-02-1, T-00-4
- Description: For a month, a category budget counts only expenses of that category dated in that month. The overall budget counts all expenses in that month, including uncategorized ones. Income never counts. A future-dated expense counts toward the month of its date.
- Done when: each example in REQ-050, REQ-051 and REQ-052 gives the stated result.

## T-05-5 Tracking figures
- Covers: REQ-046, REQ-047
- Depends on: T-05-3, T-05-4
- Description: For each budget and month, show amount spent, amount remaining (budget minus spent, negative when exceeded) and percentage used (spent divided by budget).
- Done when: a budget of 200 with 150 spent shows 150, 50 and 75%, and with 250 spent shows -50 remaining and 125%.

## T-05-6 Warning and exceeded states
- Covers: REQ-048, REQ-049
- Depends on: T-05-5
- Description: Flag a budget as exceeded when spent is greater than the budget. Show a warning when 80% or more is used and the budget is not exceeded. Exactly 100% shows the warning, not the exceeded flag.
- Done when: with a budget of 200, 159.99 shows nothing, 160 and 200 show the warning, and 200.01 shows exceeded.

## T-05-7 Tracking updates after changes
- Covers: REQ-053
- Depends on: T-05-5, T-05-6, T-02-3, T-02-4
- Description: After any add, edit (amount, date, type or category) or delete of an expense, recalculate spent, remaining, percentage and the flags for the affected budgets and months.
- Done when: each such change is reflected in the budget figures and states right away.
