# Budgets

Depends on: 01-categories, 02-transactions

**REQ-039** | EXPLICIT
The user can set a monthly budget for an expense category.
- Acceptance criteria:
  - A budget amount can be saved for any category.
  - Income transactions never count toward a category budget.

**REQ-040** | EXPLICIT
The user can set one overall monthly budget.
- Acceptance criteria:
  - An overall budget amount can be saved and is separate from category budgets.

**REQ-041** | EXPLICIT
Category budgets and the overall budget are independent: no rule ties their amounts together, and either kind can exist without the other.
- Acceptance criteria:
  - Category budgets totalling more than the overall budget are accepted.
  - A category budget can be saved when no overall budget exists.
  - An overall budget can be saved when no category budgets exist.

**REQ-042** | EXPLICIT
A budget amount must be greater than zero and have at most 2 decimal places.
- Acceptance criteria:
  - A budget of 0, a negative amount, or an amount with more than 2 decimal places is rejected.
  - Amounts such as 0.01, 100 and 100.50 are accepted.

**REQ-043** | EXPLICIT
A budget applies to every month until it is changed.
- Acceptance criteria:
  - A budget set once is used for tracking in each following month without being set again.

**REQ-044** | EXPLICIT
Editing a budget amount applies from the current month onward, and past months keep their earlier amount.
- Acceptance criteria:
  - After editing, the current and later months use the new amount.
  - Tracking for earlier months still uses the amount that applied then.

**REQ-045** | EXPLICIT
The user can delete a budget.
- Acceptance criteria:
  - After deletion, the budget is no longer tracked from the current month onward.

**REQ-046** | EXPLICIT
For each budget and month, the application shows the amount spent, the amount remaining and the percentage used.
- Acceptance criteria:
  - Amount spent is the sum of expenses counted for that budget in that month.
  - Amount remaining is the budget minus the amount spent.
  - Percentage used is the amount spent divided by the budget, as a percentage.
  - Example: a budget of 200 with 150 spent shows 150 spent, 50 remaining and 75% used.

**REQ-047** | INFERRED
When spending exceeds a budget, the amount remaining is shown as negative.
- Acceptance criteria:
  - A budget of 200 with 250 spent shows -50 remaining and 125% used.

**REQ-048** | EXPLICIT
A budget is flagged as exceeded when the amount spent is greater than the budget.
- Acceptance criteria:
  - With a budget of 200, 200.01 spent is flagged as exceeded.
  - With a budget of 200, 200 spent is not flagged as exceeded.

**REQ-049** | EXPLICIT
A budget shows a warning when 80% or more of it has been used and it has not been exceeded.
- Acceptance criteria:
  - With a budget of 200, 160 spent shows the warning.
  - With a budget of 200, 159.99 spent shows no warning.
  - With a budget of 200, 200 spent shows the warning.
  - With a budget of 200, 200.01 spent shows the exceeded flag (REQ-048), not the warning.

**REQ-050** | EXPLICIT
A category budget counts only expense transactions of that category dated within the month.
- Acceptance criteria:
  - An expense in the budgeted category in the month increases that budget's spent amount.
  - An expense in another category does not.
  - An income transaction in the budgeted category does not.
  - An expense dated in another month does not.

**REQ-051** | EXPLICIT
The overall budget counts all expense transactions dated within the month, including uncategorized ones.
- Acceptance criteria:
  - Expenses in any category and expenses with no category all increase the overall budget's spent amount.
  - Income transactions do not.

**REQ-052** | EXPLICIT
A future-dated expense counts toward the month of its date.
- Acceptance criteria:
  - An expense dated in next month does not count toward this month's budget.
  - It counts toward next month's budget.

**REQ-053** | INFERRED
Budget tracking reflects the current transactions after any add, edit or delete.
- Acceptance criteria:
  - Adding, editing (amount, date, type or category) or deleting an expense updates the spent, remaining and percentage values and the exceeded and warning states.

**REQ-061** | EXPLICIT
A newly created budget applies from the current month onward and not to past months.
- Acceptance criteria:
  - After a budget is created, the current month and later months are tracked against it.
  - Earlier months show no budget for that category (or overall) and are not tracked.
