# Monthly Spending Summary

Depends on: 01-categories, 02-transactions

**REQ-054** | EXPLICIT
For a selected calendar month, the summary shows total income, total expenses and net amount (income minus expenses).
- Acceptance criteria:
  - The three values are computed only from transactions dated in the selected month.

**REQ-055** | EXPLICIT
For a selected calendar month, the summary shows total spending per category.
- Acceptance criteria:
  - Each category with expenses in the month is listed with the sum of its expenses.
  - Income transactions are not included.

**REQ-056** | INFERRED
Expenses with no category are listed as "Uncategorized" in the per-category spending.
- Acceptance criteria:
  - Uncategorized expenses in the month appear as a single "Uncategorized" entry with their total.

**REQ-057** | EXPLICIT
For a selected calendar month, the summary shows the category with the highest spending.
- Acceptance criteria:
  - The category with the largest expense total in the month is identified.
  - The "Uncategorized" entry is a candidate when it has the largest total.

**REQ-058** | EXPLICIT
A month with no transactions shows zero totals and a "no transactions" message.
- Acceptance criteria:
  - For a month with no transactions, income, expenses and net are 0, and a "no transactions" message is displayed.

**REQ-059** | EXPLICIT
When two or more categories tie for the highest spending in a month, the summary shows all of the tied categories.
- Acceptance criteria:
  - With Food & Dining and Transport both at the highest total, both are shown as highest-spending categories.

**REQ-062** | EXPLICIT
For a month with no expenses, the summary shows a "no expenses" message in place of a highest-spending category.
- Acceptance criteria:
  - For a month with only income transactions, no category is shown as highest-spending, and a "no expenses" message is displayed.
  - Total income and net for that month are still shown.
