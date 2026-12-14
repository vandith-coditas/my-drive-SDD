# Tasks: Transactions

## T-02-1 Add a transaction
- Covers: REQ-001, REQ-002, REQ-003, REQ-006
- Depends on: T-00-1, T-00-3, T-02-2
- Description: Create a transaction from a type (income or expense), an amount and a date, with an optional description (any length) and an optional category. Date starts as today and any past or future date is accepted. If type, amount or date is missing, refuse and create nothing. Record the order in which transactions are added, because history uses it to order same-date transactions.
- Done when: a valid transaction appears in the history with the entered values, and each missing required field blocks saving.

## T-02-2 Amount validation
- Covers: REQ-004
- Depends on: T-00-3
- Description: Accept only amounts greater than zero with at most 2 decimal places. Reject 0, negative values and values with more than 2 decimals (such as 10.999). Accept 0.01, 10, 10.5 and 10.55. This validation is used by both add and edit.
- Done when: all example amounts in REQ-004 behave as stated.

## T-02-3 Edit a transaction
- Covers: REQ-007
- Depends on: T-02-1, T-02-2
- Description: Allow changing any field of an existing transaction, including its type. Apply the same validation as adding. An edited transaction keeps its original add-order position for same-date ordering.
- Done when: every field can be changed and shows the new value, and invalid edits are rejected like invalid new transactions.

## T-02-4 Delete a transaction with confirmation
- Covers: REQ-008, REQ-009
- Depends on: T-02-1
- Description: Ask the user to confirm before deleting. On confirm, remove the transaction permanently with no undo or recovery. On decline, change nothing. The deleted transaction must disappear from history, search, filters, totals, budgets and summaries.
- Done when: confirm removes it everywhere, decline leaves it untouched, and no restore option exists.
