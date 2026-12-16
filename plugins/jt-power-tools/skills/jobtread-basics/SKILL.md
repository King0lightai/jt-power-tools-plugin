---
name: jobtread-basics
description: Use whenever you work in the user's JobTread account through the JT Power Tools tools (jt_*), for any question or change about jobs, customers, Vendors, budgets, schedules, documents or messages. Covers which tool to start with, how confirmations work, what to do when a tool refuses, and the company's own procedures.
---

# Working in JobTread with JT Power Tools

## Start with a bundle

- Find a job, customer or Vendor by name with `jt_search` and use the id it returns. Don't guess ids.
- One `*_context` call beats many small reads: `jt_job_context` (one job), `jt_schedule_context`, `jt_financial_context`, `jt_crm_context`, `jt_org_context`, `jt_catalog_context`. Ask for the sections you need.
- If a result ends with a `[Next]` block, it names the next call to make. Follow it rather than inventing your own.

## The company's own procedures come first

The company may have written procedures (skills) for how it works. Before a multi-step task, check your instructions: they may list the company's procedures (skills). If they don't, call `jt_skill` with `name: "list"`: the reply names every procedure available. If one matches the task, read it with `jt_skill` and follow it. Where a company procedure and these skills disagree on how the company works, the company procedure wins.

## Changes need the user's yes

- Before a write, say what you are about to change. Where a tool takes `dry_run: true`, run that first and show the preview.
- A delete or other destructive call answers with a preview and a `confirmation_token`. Show the preview to the user and wait for an explicit yes before you call again with the token. Never pass the token on your own judgement.
- Changes need a key that can write. Deletes (including `deleteGroup`, `deleteComment`, `unlinkPayment`) need a key that can delete. If the key can't, say so before drafting.
- Amounts are in dollars. Never invent a number, price, date or name the user didn't give you or the data doesn't show.

## When a tool refuses

- **Asked to connect or reconnect their JobTread**: this person hasn't linked their own JobTread login, the link expired, or it's read-only and the task writes. Pass on what the message says. Don't retry.
- **A permission or role refusal** (`role_denied`, permission denied): their AI key level or their JobTread role doesn't allow it. Tell them what was refused. Don't get the same data or make the same change another way.
- **`role_unresolved` or a 5xx**: try once more. If it fails again, report it and stop.
- The same call failing the same way twice: stop and change the approach. Don't loop.

## Words

Use JobTread's words: Vendor (not any house term for trade partners), Customer, Job, cost item or budget line, cost group, document. Use the company's own terms where its procedures or profile define them.
