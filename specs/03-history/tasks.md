# Tasks: Transaction History, Search, Filter and Sort

## T-03-1 History list and default order
- Covers: REQ-022, REQ-023
- Depends on: T-02-1
- Description: List all transactions newest first by transaction date. For transactions on the same date, list the most recently added first, using the add order recorded at creation.
- Implementation:
  - Backend: `GET /api/transactions` with default ordering `ORDER BY date DESC, id DESC` (higher `id` means added later, which satisfies REQ-023). Returns all rows, no paging, because the specs require all transactions to be listed.
  - Frontend: history list renders the API order unchanged.
  - Tests: three transactions with the same date return the last added first; dates are ordered latest to earliest.
- Done when: with no search, filters or sort, all transactions are listed in the specified order.

## T-03-2 Search
- Covers: REQ-024, REQ-025
- Depends on: T-03-1, T-01-3
- Description: Match the search text against the description and the category name, as a partial, case-insensitive match. Update the listed results after every change to the search text without a submit step. Category matching uses the current category name.
- Implementation:
  - Backend: query parameter `q`. Match the text against `description` and the category name with a case-insensitive partial match. Use PostgreSQL `ILIKE` with an explicit escape character; escape `%`, `_` and the escape character in the search text so they are matched literally. Case-insensitivity for non-ASCII letters depends on the database's collation/locale, so create the database with a UTF-8 locale that handles it and cover an accented-letter case in tests.
  - Frontend: search box sends the request as the user types, debounced by about 250 ms, with no submit step. Out-of-date responses must not overwrite newer ones.
  - Tests: "foo" finds description "Food" and category "Food & Dining"; "FOO" same result; `%` matches only a literal percent sign.
- Done when: "foo" finds a "Food" description and a "Food & Dining" category, "FOO" gives identical results, and non-matching transactions are not listed.

## T-03-3 Filters
- Covers: REQ-026, REQ-027, REQ-028, REQ-029, REQ-060
- Depends on: T-03-1
- Description: Provide filters for type, category, date range and amount range. Date and amount range boundaries are inclusive. A transaction exactly on a boundary is listed, one day or 0.01 outside is not.
- Implementation:
  - Backend: query parameters `type`, `category_id`, `date_from`, `date_to`, `amount_min`, `amount_max`. Ranges are inclusive: `date >= date_from`, `date <= date_to`, `amount_cents >= min`, `amount_cents <= max`. Amount bounds are parsed with `parse_amount` rules (but allow 0 as a lower bound), compared in cents.
  - Frontend: filter controls update the query; an inverted range (from later than to) returns an empty list rather than an error.
  - Tests: transaction exactly on each boundary is included; one day or 0.01 outside is excluded.
- Done when: each filter lists only matching transactions and boundary examples in REQ-060 pass.

## T-03-4 Combine search and filters
- Covers: REQ-030
- Depends on: T-03-2, T-03-3
- Description: Apply the search and all active filters together so a transaction is listed only if it satisfies every one of them.
- Implementation:
  - Backend: all parameters are combined with AND in one query.
  - Frontend: one shared query state object holds search, filters and sort so they are always sent together.
  - Tests: search + type + date range returns only transactions meeting all three.
- Done when: a search term with a type filter and a date range lists only transactions meeting all three.

## T-03-5 Sort
- Covers: REQ-031
- Depends on: T-03-1
- Description: Allow sorting by date, amount, category or description, each ascending or descending, applied to the transactions left after search and filters.
- Implementation:
  - Backend: `sort` (`date`, `amount`, `category`, `description`) and `order` (`asc`, `desc`). Category and description sort by the displayed text, case-insensitively. Ties are broken by `date DESC, id DESC`. Sorting is applied after search and filters.
  - Spec gaps handled by default (confirm if different behaviour is wanted): transactions without a category sort by the label "Uncategorized"; empty descriptions sort as empty text.
  - Tests: eight sort/order combinations on a fixed data set.
- Done when: all eight sort combinations order the filtered list correctly.

## T-03-6 Empty results and reset
- Covers: REQ-032, REQ-033
- Depends on: T-03-4, T-03-5
- Description: When nothing matches, show a "no transactions found" message. Provide one action that empties the search text, removes all filters and restores the default order of T-03-1.
- Implementation:
  - Frontend: when the list is empty and any search or filter is active, show "no transactions found". A single "clear all" action resets the shared query state (search text empty, no filters, default sort) and reloads.
  - Tests: component tests for the message and for clear-all restoring the full default list.
- Done when: a no-match combination shows the message, and the reset action restores the full default history.
