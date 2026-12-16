---
name: jobtread-budgets
description: Use when the user asks about or wants to change a JobTread job budget - finding a line item, changing quantities, costs or prices, adding lines or cost groups, setting up selections, importing from the catalog, or comparing a budget with an earlier backup.
---

# Job budgets

## Find the lines first

- `jt_budget_find` with the job id and a name (or words from the description). It returns each line's id, its cost group path ("Construction > Plumbing > Rough-In"), cost code and cost type. Use those ids. Don't edit by name.
- When two lines match, show both and ask which one.
- For totals, profit and margin across the job, use `jt_financial_context` or `jt_job_context`, not a sum you work out by hand.

## Change lines with `jt_budget_write`

- One line: `updateItem`. Up to six lines: `bulkUpdate` with one patch each. More than that, or a change that depends on reading many lines: use a `jt_code` script (see the jobtread-bulk-changes skill).
- New line: `createItem` (`jobId` + `name`, plus `costGroupId` to place it). New group: `createGroup`. Selections are cost groups with `minSelectionsRequired`, `maxSelectionsAllowed` and the `showChildCosts` / `showChildren` / `showDescription` flags.
- Move a row with `reorder`. Move a line to another group with `updateItem` + `costGroupId2`.
- `deleteGroup` (needs a key that can delete) on a large group can answer `complete: false`. Call it again with the same `costGroupId` and the same `confirmation_token` until it finishes.
- Run the write with `dry_run: true` first and show the user the preview. Then make the real call.

## Cost, price and markup

- `unitCost` is what the company pays. `unitPrice` is what the customer pays. Change the one the user meant, and say which.
- Don't assume a markup or margin. Use the figure the user gives, or the one in the company's profile or procedures. If there is neither, ask.

## Catalog and backups

- Catalog items and templates are not job lines: read them with `jt_catalog_context` and change them with `jt_catalog_write`. Bring a catalog group into a job with `jt_budget_write` `importCatalogGroup`.
- "What changed since the backup?": `jt_budget_compare` lists added, removed and changed lines with the fields that differ.
