# Tasks: Shared Rules

Open decision before any implementation: the technology stack has not been chosen. Record it here or in a shared decisions file once approved. The tasks below are written to be stack-neutral.

## T-00-1 Persist all application data
- Covers: REQ-010
- Depends on: none
- Description: Store transactions, categories (user-created) and budgets so they survive closing and reopening the application. Load stored data at start. Save on every add, edit, delete, rename and budget change, so a change is never lost if the application is closed right after it. A failed save must not leave partially changed data visible.
- Done when: data created in one session is fully present in the next session (all acceptance criteria of REQ-010).

## T-00-2 Single user without login
- Covers: REQ-011
- Depends on: none
- Description: No sign-in, account or user-selection step exists. All data belongs to the one user and every feature is reachable on first open.
- Done when: every feature can be used from a fresh start with no credentials.

## T-00-3 Shared money handling
- Covers: REQ-005 (supports REQ-004, REQ-042)
- Depends on: none
- Description: Provide one shared way to read, validate, add, compare and display monetary amounts, used by transactions, totals, budgets and summaries. Amounts are exact to 2 decimal places and sums must not produce rounding drift (for example 0.1 + 0.2 equals 0.30). There is no currency choice and no conversion.
- Done when: sums and comparisons of amounts with 2 decimal places are exact, and no currency selection exists anywhere.

## T-00-4 Shared calendar-month rules
- Covers: supports REQ-036, REQ-044, REQ-052, REQ-054
- Depends on: none
- Description: Define once what "a month" is (calendar month from the first to the last day) and how a transaction date maps to a month, including future dates. Totals, budgets and the summary must all use this same definition and the same "current month".
- Done when: a transaction dated on the last day or first day of a month is assigned to the correct month in every module.
