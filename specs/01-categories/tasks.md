# Tasks: Categories

## T-01-1 Built-in categories
- Covers: REQ-012, REQ-018 (built-in part)
- Depends on: T-00-1
- Description: Provide the 15 approved built-in categories on first use with exactly the approved names. Mark them as built-in so that rename and delete are refused for them. Built-in categories are always present, including after restarts.
- Done when: all 15 names are available at first start, and rename or delete of any built-in category is not possible.

## T-01-2 Create user categories with unique names
- Covers: REQ-013, REQ-014, REQ-015
- Depends on: T-01-1
- Description: Allow creating a category with any non-empty name and no length limit. Reject a name equal to an existing category (built-in or user-created) when compared ignoring letter case. The same category list is offered for both income and expense transactions.
- Done when: "food" and "FOOD" are rejected when "Food" exists, "groceries" is rejected as a built-in duplicate, and a new unique category is usable on both income and expense transactions.

## T-01-3 Rename user-created categories
- Covers: REQ-019, REQ-014, REQ-018
- Depends on: T-01-2
- Description: Allow renaming a user-created category, applying the same uniqueness rule as creation. Transactions refer to the category itself, not to its old text, so they show the new name immediately.
- Done when: after a rename, the history and summaries show the new name and a rename to an existing name (any letter case) is rejected.

## T-01-4 Category assignment and Uncategorized label
- Covers: REQ-016, REQ-017
- Depends on: T-01-1, T-02-1
- Description: A transaction may have no category or exactly one. Wherever a transaction with no category is shown (history, search results, summaries), show the label "Uncategorized".
- Done when: a transaction saves with zero or one category, a second one cannot be assigned, and "Uncategorized" appears wherever a category is displayed for a transaction without one.

## T-01-5 Delete user-created categories
- Covers: REQ-020, REQ-021, REQ-018
- Depends on: T-01-2, T-02-1, T-05-2
- Description: Allow deleting a user-created category only when no transaction uses it. If any transaction uses it, refuse and leave the category and all transactions unchanged. When deletion is allowed and the category has a budget, remove that budget with it. Built-in categories can never be deleted.
- Done when: deleting an unused category succeeds and removes its budget, deleting a used category is refused with everything unchanged.
