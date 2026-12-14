# Categories

Depends on: 02-transactions (category usage check), 05-budgets (budget removal on category deletion, REQ-021)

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
