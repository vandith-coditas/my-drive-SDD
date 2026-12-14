# Tasks: Categories

## T-01-1 Built-in categories
- Covers: REQ-012, REQ-018 (built-in part)
- Depends on: T-00-1
- Description: Provide the 15 approved built-in categories on first use with exactly the approved names. Mark them as built-in so that rename and delete are refused for them. Built-in categories are always present, including after restarts.
- Implementation:
  - Backend: `categories` table with `id`, `name`, `name_key` (the name lowercased with casefold, unique) and `is_builtin`. Seed the 15 approved names through an idempotent step on startup (insert only the missing ones).
  - API: `GET /api/categories` returns all categories with `id`, `name`, `is_builtin`, built-in first in the approved order, then user-created alphabetically.
  - Frontend: category selector and category list read from this endpoint through one shared data hook.
  - Tests: first start returns exactly 15 built-ins with the approved names; restart does not duplicate them.
- Done when: all 15 names are available at first start, and rename or delete of any built-in category is not possible.

## T-01-2 Create user categories with unique names
- Covers: REQ-013, REQ-014, REQ-015
- Depends on: T-01-1
- Description: Allow creating a category with any non-empty name and no length limit. Reject a name equal to an existing category (built-in or user-created) when compared ignoring letter case. The same category list is offered for both income and expense transactions.
- Implementation:
  - Backend: `POST /api/categories` with `{name}`. Trim surrounding whitespace, reject an empty result (422). Compute `name_key` and rely on the unique constraint plus an explicit check, returning 409 with a clear message on a duplicate. No length limit.
  - Frontend: create form shows the duplicate/empty error next to the field and refreshes the list on success.
  - Tests: "Food" then "food" and "FOOD" rejected; "groceries" rejected; unique name accepted and selectable for both income and expense.
- Done when: "food" and "FOOD" are rejected when "Food" exists, "groceries" is rejected as a built-in duplicate, and a new unique category is usable on both income and expense transactions.

## T-01-3 Rename user-created categories
- Covers: REQ-019, REQ-014, REQ-018
- Depends on: T-01-2
- Description: Allow renaming a user-created category, applying the same uniqueness rule as creation. Transactions refer to the category itself, not to its old text, so they show the new name immediately.
- Implementation:
  - Backend: `PATCH /api/categories/{id}` with `{name}`. Refuse built-in categories (403 or 409 with a message). Same trimming and `name_key` uniqueness check as creation, ignoring the category being renamed so changing only letter case is allowed.
  - Data: transactions hold `category_id`, never the name text, so the new name is shown everywhere automatically.
  - Frontend: rename is offered only for user-created categories; after success, refresh categories and transaction lists.
  - Tests: rename reflected in `GET /api/transactions`; rename to an existing name in another letter case rejected.
- Done when: after a rename, the history and summaries show the new name and a rename to an existing name (any letter case) is rejected.

## T-01-4 Category assignment and Uncategorized label
- Covers: REQ-016, REQ-017
- Depends on: T-01-1, T-02-1
- Description: A transaction may have no category or exactly one. Wherever a transaction with no category is shown (history, search results, summaries), show the label "Uncategorized".
- Implementation:
  - Backend: `transactions.category_id` is nullable with a foreign key to `categories`. A transaction accepts one `category_id` or none. API responses return `category: null` when none; the display label is produced by the frontend.
  - Frontend: one shared `categoryLabel(tx)` helper returns "Uncategorized" for `null`. It is used by the history, search results, per-category summary and filters.
  - Tests: save with and without category; payload with several categories is rejected (422); a transaction without a category shows "Uncategorized" in the history component test.
- Done when: a transaction saves with zero or one category, a second one cannot be assigned, and "Uncategorized" appears wherever a category is displayed for a transaction without one.

## T-01-5 Delete user-created categories
- Covers: REQ-020, REQ-021, REQ-018
- Depends on: T-01-2, T-02-1, T-05-2
- Description: Allow deleting a user-created category only when no transaction uses it. If any transaction uses it, refuse and leave the category and all transactions unchanged. When deletion is allowed and the category has a budget, remove that budget with it. Built-in categories can never be deleted.
- Implementation:
  - Backend: `DELETE /api/categories/{id}`. Steps in order inside one database transaction: refuse built-ins; if any transaction references the category return 409 and change nothing; otherwise delete all `budget_versions` rows for that category and then the category.
  - Frontend: delete is offered only for user-created categories; a 409 shows "category is used by transactions" and leaves everything as is.
  - Tests: unused category with a budget is deleted and its budget is gone; used category returns 409 with category and transactions unchanged; built-in refused.
- Done when: deleting an unused category succeeds and removes its budget, deleting a used category is refused with everything unchanged.
