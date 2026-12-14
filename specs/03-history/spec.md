# Transaction History, Search, Filter and Sort

Depends on: 02-transactions, 01-categories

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

**REQ-060** | EXPLICIT
The date range and amount range filters include their boundary values.
- Acceptance criteria:
  - A transaction dated exactly on the range's start date or end date is listed.
  - A transaction whose amount equals exactly the range's minimum or maximum is listed.
  - A transaction one day or 0.01 outside the range is not listed.
