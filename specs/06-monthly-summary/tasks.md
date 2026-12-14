# Tasks: Monthly Spending Summary

## T-06-1 Month totals
- Covers: REQ-054
- Depends on: T-04-2
- Description: For a selected calendar month, show total income, total expenses and net (income minus expenses), computed only from transactions dated in that month.
- Implementation:
  - Backend: `GET /api/summary?month=YYYY-MM` returns `income`, `expenses` and `net` for the month, reusing the totals calculation from T-04-2.
  - Frontend: summary view with a month picker defaulting to the current month.
  - Tests: only transactions dated in the month are counted.
- Done when: the three values match the month's transactions only.

## T-06-2 Spending per category
- Covers: REQ-055, REQ-056
- Depends on: T-06-1, T-01-4
- Description: List each category with expenses in the month and the sum of its expenses. Income is excluded. Expenses without a category appear as one "Uncategorized" entry.
- Implementation:
  - Backend: the same endpoint returns `by_category`: a list of `{category_id or null, name, total}` for expenses grouped by category, where `category_id = null` is returned as one entry that the frontend labels "Uncategorized". Income is excluded.
  - Tests: category totals add up to the month's expenses; uncategorized expenses appear as a single entry.
- Done when: category totals add up to the month's total expenses, with uncategorized shown separately.

## T-06-3 Highest-spending category
- Covers: REQ-057, REQ-059, REQ-062
- Depends on: T-06-2
- Description: Identify the category with the largest expense total in the month, including "Uncategorized" as a candidate. If several categories tie, show all of them. If the month has no expenses, show a "no expenses" message instead, while still showing income and net.
- Implementation:
  - Backend: `highest_categories` is the list of all entries in `by_category` that share the maximum total (several entries on a tie, one entry otherwise). When the month has no expenses the list is empty.
  - Frontend: show all returned names; when the list is empty show "no expenses" while still showing income and net.
  - Tests: tie returns both categories; Uncategorized can be the highest; income-only month returns an empty list.
- Done when: a tie shows both categories, and an income-only month shows the message.

## T-06-4 Empty month
- Covers: REQ-058
- Depends on: T-06-1
- Description: For a month with no transactions, show 0 for income, expenses and net, and a "no transactions" message.
- Implementation:
  - Backend: for a month with no transactions return `0.00` for income, expenses and net, an empty `by_category` and an empty `highest_categories`.
  - Frontend: when the month has no transactions at all, show "no transactions" (this takes priority over "no expenses" from T-06-3).
  - Tests: empty month returns zeros and the message is displayed.
- Done when: a month with no transactions shows zeros and the message.
