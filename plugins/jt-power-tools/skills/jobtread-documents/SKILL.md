---
name: jobtread-documents
description: Use when the user wants to create, edit, send or record a payment on a JobTread document - an estimate, invoice, progress invoice, change order, purchase order or Vendor bill - or work with document templates.
---

# Documents

All document changes go through `jt_document_write`, one call at a time. A `jt_code` script can't plan them.

## Editing line items replaces all of them

`lineItems` on `updateDocument` is a full replace, not a merge. Any line you leave out is deleted. Before an edit:

1. Read the document's current lines with `jt_raw_query`: the document's cost items, nested groups included. `jt_job_context`'s documents section lists documents but not their lines, so it isn't enough.
2. Apply the user's change to that full list.
3. Send the whole list back, and tell the user how many lines go in.

## Creating

- `createDocument`, or `createFromTemplate` with a `documentTemplateId` when the company has a template for it. `createProgressInvoice` builds a draft invoice for a percent or dollar amount of the job's budget, so don't hand-build those lines. Each call makes another draft, so don't repeat it after an unclear answer: check the job's documents first.
- Don't guess who it's from or to. Leave both parties off and JobTread fills them in as its own web app does.
- A Vendor bill or Vendor order needs the Vendor's account id as `accountId`. `fromName` is only display text and doesn't pick the Vendor.
- Amounts are in dollars. `taxRate` is a fraction (0.08, not 8). Tax isn't worked out for you: set `tax` and `taxName` if the document needs it.
- Header text is `description` and footer text is `footer`. Pass `""` to clear one.

## Sending reaches the customer or Vendor

`send` emails the document. Before you call it, tell the user who it goes to and what it is, and wait for an explicit yes. Never send as a side effect of another request.

## Payments

`createPayment` records a payment. `linkPayment` and `unlinkPayment` (needs a key that can delete) tie it to a document. Confirm the amount and the document with the user first.
