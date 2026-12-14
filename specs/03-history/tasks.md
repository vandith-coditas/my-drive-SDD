# Tasks: Transaction History, Search, Filter and Sort

## T-03-1 History list and default order
- Covers: REQ-022, REQ-023
- Depends on: T-02-1
- Description: List all transactions newest first by transaction date. For transactions on the same date, list the most recently added first, using the add order recorded at creation.
- Done when: with no search, filters or sort, all transactions are listed in the specified order.

## T-03-2 Search
- Covers: REQ-024, REQ-025
- Depends on: T-03-1, T-01-3
- Description: Match the search text against the description and the category name, as a partial, case-insensitive match. Update the listed results after every change to the search text without a submit step. Category matching uses the current category name.
- Done when: "foo" finds a "Food" description and a "Food & Dining" category, "FOO" gives identical results, and non-matching transactions are not listed.

## T-03-3 Filters
- Covers: REQ-026, REQ-027, REQ-028, REQ-029, REQ-060
- Depends on: T-03-1
- Description: Provide filters for type, category, date range and amount range. Date and amount range boundaries are inclusive. A transaction exactly on a boundary is listed, one day or 0.01 outside is not.
- Done when: each filter lists only matching transactions and boundary examples in REQ-060 pass.

## T-03-4 Combine search and filters
- Covers: REQ-030
- Depends on: T-03-2, T-03-3
- Description: Apply the search and all active filters together so a transaction is listed only if it satisfies every one of them.
- Done when: a search term with a type filter and a date range lists only transactions meeting all three.

## T-03-5 Sort
- Covers: REQ-031
- Depends on: T-03-1
- Description: Allow sorting by date, amount, category or description, each ascending or descending, applied to the transactions left after search and filters.
- Done when: all eight sort combinations order the filtered list correctly.

## T-03-6 Empty results and reset
- Covers: REQ-032, REQ-033
- Depends on: T-03-4, T-03-5
- Description: When nothing matches, show a "no transactions found" message. Provide one action that empties the search text, removes all filters and restores the default order of T-03-1.
- Done when: a no-match combination shows the message, and the reset action restores the full default history.
