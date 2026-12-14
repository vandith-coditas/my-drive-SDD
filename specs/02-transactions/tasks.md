# Tasks: Transactions

## T-02-1 Add a transaction
- Covers: REQ-001, REQ-002, REQ-003, REQ-006
- Depends on: T-00-1, T-00-3, T-02-2
- Description: Create a transaction from a type (income or expense), an amount and a date, with an optional description (any length) and an optional category. Date starts as today and any past or future date is accepted. If type, amount or date is missing, refuse and create nothing. Record the order in which transactions are added, because history uses it to order same-date transactions.
- Implementation:
  - Backend: `transactions` table with `id` (`BIGINT` identity column, also the add order), `type` (`income` or `expense`, enforced by an enum or check constraint), `amount_cents` (`BIGINT`, check constraint greater than 0), `date` (`DATE`), `description` (nullable text, no length limit), `category_id` (nullable). `POST /api/transactions` validates with Pydantic and returns 422 with a per-field message for a missing or invalid `type`, `amount` or `date`.
  - Frontend: add form with type, amount, date (pre-filled with the browser's local today), description and category. Required fields are checked before submit and server errors are shown per field.
  - Tests: valid create; each missing required field returns 422 and creates no row; past and future dates accepted.
- Done when: a valid transaction appears in the history with the entered values, and each missing required field blocks saving.

## T-02-2 Amount validation
- Covers: REQ-004
- Depends on: T-00-3
- Description: Accept only amounts greater than zero with at most 2 decimal places. Reject 0, negative values and values with more than 2 decimals (such as 10.999). Accept 0.01, 10, 10.5 and 10.55. This validation is used by both add and edit.
- Implementation:
  - Backend: Pydantic field validator calls `parse_amount` from T-00-3. Used by both create and update payloads.
  - Frontend: amount input validated with the same rule on the client for immediate feedback; the server remains the authority.
  - Tests: table of amounts: `0`, `-5`, `10.999` rejected; `0.01`, `10`, `10.5`, `10.55` accepted.
- Done when: all example amounts in REQ-004 behave as stated.

## T-02-3 Edit a transaction
- Covers: REQ-007
- Depends on: T-02-1, T-02-2
- Description: Allow changing any field of an existing transaction, including its type. Apply the same validation as adding. An edited transaction keeps its original add-order position for same-date ordering.
- Implementation:
  - Backend: `PUT /api/transactions/{id}` replaces all editable fields (type, amount, date, description, category) with the same validation as create. The row keeps its `id`, so its add order does not change. Unknown id returns 404.
  - Frontend: edit form re-uses the add form pre-filled; saving refreshes the history, totals, budgets and summary data.
  - Tests: change each field individually, including type income to expense; invalid values rejected.
- Done when: every field can be changed and shows the new value, and invalid edits are rejected like invalid new transactions.

## T-02-4 Delete a transaction with confirmation
- Covers: REQ-008, REQ-009
- Depends on: T-02-1
- Description: Ask the user to confirm before deleting. On confirm, remove the transaction permanently with no undo or recovery. On decline, change nothing. The deleted transaction must disappear from history, search, filters, totals, budgets and summaries.
- Implementation:
  - Backend: `DELETE /api/transactions/{id}` hard-deletes the row (no soft-delete flag, no recycle bin). Unknown id returns 404.
  - Frontend: a confirmation dialog is shown first. Only on confirm is the request sent; cancel sends nothing. After success, refresh history, totals, budgets and summary.
  - Tests: confirm deletes and the transaction is absent from list, totals and budgets; cancel leaves it; no endpoint exists to restore.
- Done when: confirm removes it everywhere, decline leaves it untouched, and no restore option exists.
