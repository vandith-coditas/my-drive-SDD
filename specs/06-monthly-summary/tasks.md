# Tasks: Monthly Spending Summary

## T-06-1 Month totals
- Covers: REQ-054
- Depends on: T-04-2
- Description: For a selected calendar month, show total income, total expenses and net (income minus expenses), computed only from transactions dated in that month.
- Done when: the three values match the month's transactions only.

## T-06-2 Spending per category
- Covers: REQ-055, REQ-056
- Depends on: T-06-1, T-01-4
- Description: List each category with expenses in the month and the sum of its expenses. Income is excluded. Expenses without a category appear as one "Uncategorized" entry.
- Done when: category totals add up to the month's total expenses, with uncategorized shown separately.

## T-06-3 Highest-spending category
- Covers: REQ-057, REQ-059, REQ-062
- Depends on: T-06-2
- Description: Identify the category with the largest expense total in the month, including "Uncategorized" as a candidate. If several categories tie, show all of them. If the month has no expenses, show a "no expenses" message instead, while still showing income and net.
- Done when: a tie shows both categories, and an income-only month shows the message.

## T-06-4 Empty month
- Covers: REQ-058
- Depends on: T-06-1
- Description: For a month with no transactions, show 0 for income, expenses and net, and a "no transactions" message.
- Done when: a month with no transactions shows zeros and the message.
