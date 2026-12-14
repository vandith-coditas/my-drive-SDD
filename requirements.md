# Expense Tracker: Functional Requirements

## Confirmed Requirements

### Transactions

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

**REQ-005** | EXPLICIT
All amounts in the application use a single currency, with no currency selection or conversion.
- Acceptance criteria:
  - No transaction or budget has a currency choice.
  - All totals are plain sums of the entered amounts.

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

**REQ-010** | EXPLICIT
Transactions, categories and budgets persist between visits.
- Acceptance criteria:
  - Data added in one visit is present when the application is opened again.

**REQ-011** | EXPLICIT
The application serves a single user and requires no login.
- Acceptance criteria:
  - All features are available without any sign-in or account creation.

### Categories

**REQ-012** | EXPLICIT
The application provides these built-in categories: Salary, Freelance, Investments, Gifts, Food & Dining, Groceries, Transport, Housing, Utilities, Healthcare, Entertainment, Shopping, Education, Travel, Other.
- Acceptance criteria:
  - On first use, all 15 categories are available for selection, with exactly these names.

**REQ-013** | EXPLICIT
The user can create their own categories in addition to the built-in ones.
- Acceptance criteria:
  - A new category with a unique name is saved and can be assigned to transactions.
  - A category name has no maximum length.

**REQ-014** | EXPLICIT
Category names must be unique, ignoring letter case.
- Acceptance criteria:
  - When a category named "Food" exists, creating "food" or "FOOD" is rejected.
  - Creating a category with the same name as a built-in category (e.g. "groceries"), in any letter case, is rejected.
  - Renaming a category to a name already used by another category, in any letter case, is rejected.

**REQ-015** | EXPLICIT
Income and expense transactions share one category list.
- Acceptance criteria:
  - Every category can be assigned to both income and expense transactions.

**REQ-016** | EXPLICIT
Assigning a category to a transaction is optional, and a transaction has at most one category.
- Acceptance criteria:
  - A transaction can be saved with no category.
  - A transaction can be saved with exactly one category.
  - A second category cannot be assigned to the same transaction.

**REQ-017** | EXPLICIT
A transaction with no category is shown as "Uncategorized" in the history and in summaries.
- Acceptance criteria:
  - Wherever a category is shown for a transaction with none, the label "Uncategorized" is displayed.

**REQ-018** | EXPLICIT
Built-in categories cannot be renamed or deleted.
- Acceptance criteria:
  - Renaming a built-in category is not possible.
  - Deleting a built-in category is not possible.

**REQ-019** | EXPLICIT
The user can rename a user-created category, and existing transactions show the new name.
- Acceptance criteria:
  - After renaming, the category appears under the new name in the category list.
  - Transactions previously assigned to it show the new name in the history.

**REQ-020** | EXPLICIT
The user can delete a user-created category only when no transaction uses it.
- Acceptance criteria:
  - Deleting a user-created category that has no transactions removes it from the category list.
  - Deleting a category that has one or more transactions is blocked, and the category and its transactions remain unchanged.

**REQ-021** | EXPLICIT
When a user-created category with no transactions is deleted, its budget is removed with it.
- Acceptance criteria:
  - After such a deletion, no budget exists for that category.

### Transaction History, Search, Filter and Sort

**REQ-022** | EXPLICIT
The history lists all transactions, newest first by transaction date.
- Acceptance criteria:
  - With no search, filter or sort applied, every transaction is listed.
  - Transactions are ordered by date from latest to earliest.

**REQ-023** | EXPLICIT
Transactions on the same date are listed with the most recently added first.
- Acceptance criteria:
  - Two transactions with the same date, added one after the other, are listed with the later-added one first.

**REQ-024** | EXPLICIT
Search matches transactions by description or category name, using partial, case-insensitive matching.
- Acceptance criteria:
  - Searching "foo" lists a transaction whose description contains "Food" and one whose category is "Food & Dining".
  - Searching "FOO" returns the same results as "foo".
  - Transactions matching neither description nor category are not listed.

**REQ-025** | EXPLICIT
Search results update as the user types.
- Acceptance criteria:
  - After each change to the search text, the listed transactions reflect the current text without a separate submit action.

**REQ-026** | EXPLICIT
The user can filter transactions by type.
- Acceptance criteria:
  - Filtering by income lists only income transactions.
  - Filtering by expense lists only expense transactions.

**REQ-027** | EXPLICIT
The user can filter transactions by category.
- Acceptance criteria:
  - Filtering by a category lists only transactions assigned to that category.

**REQ-028** | EXPLICIT
The user can filter transactions by date range.
- Acceptance criteria:
  - Setting a date range lists only transactions dated within it.
  - Transactions outside the range are not listed.

**REQ-029** | EXPLICIT
The user can filter transactions by amount range.
- Acceptance criteria:
  - Setting an amount range lists only transactions whose amount is within it.
  - Transactions outside the range are not listed.

**REQ-060** | EXPLICIT
The date range and amount range filters include their boundary values.
- Acceptance criteria:
  - A transaction dated exactly on the range's start date or end date is listed.
  - A transaction whose amount equals exactly the range's minimum or maximum is listed.
  - A transaction one day or 0.01 outside the range is not listed.

**REQ-030** | EXPLICIT
Search and all filters can be combined, and a transaction is listed only if it satisfies all of them.
- Acceptance criteria:
  - With a search term, a type filter and a date range set together, only transactions satisfying all three are listed.

**REQ-031** | EXPLICIT
The user can sort transactions by date, amount, category or description, in ascending or descending order.
- Acceptance criteria:
  - Each of the four fields can be sorted ascending.
  - Each of the four fields can be sorted descending.
  - Sorting applies to the transactions remaining after search and filters.

**REQ-032** | EXPLICIT
When no transactions match the current search and filters, a "no transactions found" message is shown.
- Acceptance criteria:
  - A search or filter combination with no matches shows the message and lists no transactions.

**REQ-033** | EXPLICIT
The user can clear all search, filters and sort in a single action.
- Acceptance criteria:
  - After the action, the search text is empty, no filters are applied, and the history returns to the default order of REQ-022 and REQ-023.

### Totals

**REQ-034** | EXPLICIT
The application shows all-time total income, total expenses and remaining balance.
- Acceptance criteria:
  - Total income is the sum of all income transactions.
  - Total expenses is the sum of all expense transactions.
  - Remaining balance is total income minus total expenses.

**REQ-035** | EXPLICIT
A negative remaining balance is shown as negative.
- Acceptance criteria:
  - When total expenses exceed total income, the balance is displayed as a negative amount.

**REQ-036** | EXPLICIT
The user can select a calendar month and see total income, total expenses and remaining balance for that month.
- Acceptance criteria:
  - Selecting a month shows totals computed only from transactions dated in that month.
  - The monthly balance is the month's income minus the month's expenses.

**REQ-037** | EXPLICIT
Totals are not affected by search or filters.
- Acceptance criteria:
  - Applying or changing a search or filter does not change the displayed totals.

**REQ-038** | INFERRED
Totals reflect the current transactions after any add, edit or delete.
- Acceptance criteria:
  - After adding a transaction, the totals include it.
  - After editing a transaction's amount, date or type, the totals reflect the change.
  - After deleting a transaction, the totals no longer include it.

### Budgets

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

**REQ-061** | EXPLICIT
A newly created budget applies from the current month onward and not to past months.
- Acceptance criteria:
  - After a budget is created, the current month and later months are tracked against it.
  - Earlier months show no budget for that category (or overall) and are not tracked.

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

### Monthly Spending Summary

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

**REQ-059** | EXPLICIT
When two or more categories tie for the highest spending in a month, the summary shows all of the tied categories.
- Acceptance criteria:
  - With Food & Dining and Transport both at the highest total, both are shown as highest-spending categories.

**REQ-062** | EXPLICIT
For a month with no expenses, the summary shows a "no expenses" message in place of a highest-spending category.
- Acceptance criteria:
  - For a month with only income transactions, no category is shown as highest-spending, and a "no expenses" message is displayed.
  - Total income and net for that month are still shown.

**REQ-058** | EXPLICIT
A month with no transactions shows zero totals and a "no transactions" message.
- Acceptance criteria:
  - For a month with no transactions, income, expenses and net are 0, and a "no transactions" message is displayed.

## Unresolved Requirements

None. All requirements are confirmed.

## Out of Scope

- Recurring transactions
- Multiple accounts
- Export or import of data
- Attachments or receipts
- Reminders or notifications
