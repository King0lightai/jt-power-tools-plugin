---
name: jobtread-reports-and-queries
description: Use when the user wants a list, report, count, total or comparison across JobTread data that a single job or schedule view doesn't answer - for example all open jobs with their customer, invoices by status, jobs over budget, or time by person - or when you are about to write a jt_data_view or jt_raw_query call.
---

# Reports and custom queries

Go down this list and stop at the first tool that answers the question.

## 1. A context bundle

The `*_context` tools already answer most "show me" questions (see the jobtread-basics skill).

## 2. `jt_data_view`, for tables and grouped totals

- Call `jt_data_view_fields` for the entity type first, and use only the field names it returns.
- Custom fields are columns named `cf:<field name>`, spelled exactly as the fields list shows them. They exist on jobs, customers, Vendors, locations and daily logs only, and can't be sorted on.
- On job views, `projectedCost`, `projectedPrice`, `projectedPriceWithTax` and `actualCost` are JobTread's own figures, and can be filtered and sorted on. `projectedPrice` is empty on a job with no approved customer orders. `projectedProfit`, `projectedMargin` and `projectedMarginPct` are worked out from those two, and are empty when either is.
- `budgetedCost`, `budgetedPrice`, `budgetedProfit`, `budgetedMargin` and `budgetedMarginPct` add up the budget's line items instead. They cap each page at 25 rows and can't be filtered or sorted on.
- Group mode groups and totals scalar fields only. To total money by document, use the document's own amount fields from the fields list.

## 3. `jt_raw_query`, last

1. Look for a query that already works: `jt_captured_queries` holds real queries the team's JobTread pages ran.
2. Look up field names with `jt_knowledge`. Most failures are a field that doesn't exist on that type. Never guess one.
3. Keep each query narrow: a few fields and one or two nested lists. A `413` means the query is too big, so split it into smaller queries. Don't retry it unchanged.
4. A list returns at most 100 items. Follow `nextPage` to get the rest. Pass `intent` (for example "overdue invoices") on a large read so only the matching sections come back.
5. It only reads. Changes go through the `*_write` tools.

## 4. Many pages or a join: `jt_code`

When an answer needs many pages or several lists put together, write a `jt_code` script that pages and filters inside the script and returns only the result. When a count matters, count it two ways and report both if they differ.

## Refused?

Raw queries and data views can be refused for some roles. Tell the user. Don't rebuild the same data from other tools.
