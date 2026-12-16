---
name: jobtread-bulk-changes
description: Use when the user wants the same change made to many JobTread budget lines, tasks, files, jobs or contacts at once (reprice every line in a group, shift a set of task dates, retag files, set a job custom field across jobs), or wants to undo such a change. Covers jt_code plans, approval and jt_code_undo.
---

# Many changes at once: `jt_code` plans

A `jt_code` script calls the other tools from inside one run. Reads run straight away. Changes don't: they come back as a plan for the user to approve.

## What a plan can hold

Only these changes:

- `jt_budget_write`: `updateItem`, `bulkUpdate`, `createItem`, `updateGroup`, `createGroup` (without `lineItems` or `files`).
- `jt_comment_write`: `createComment`, without `files`.
- `jt_task_write`: `create`, `update`, `acceptAssignment`.
- `jt_time_entry_write`: `updateTimeEntry`, without `endNow`, `startedAt` or `endedAt`.
- `jt_catalog_write`: `updateCostCode`, `updateCostType`, `updateUnit`, `updateTaskType`.
- `jt_contact_write`: `updateContact`, `updateLocation`, `updateAccount`, without `suffixIfNecessary`, `notify` or `parseAddress: true`.
- `jt_files`: `updateFile` (name, description, folder, `fileTagIds`), without `annotatedUploadRequestId`; job-level files only (a photo on a comment or daily log answers "no permission"). Undo can't put back the tags of a file that had more than 100.
- `jt_job_write`: `update`, without `parameters`, `closedOn` or `number`.

`customFieldValues` may be planned on jobs, contacts, locations and accounts: key each by its custom field **id** (the id a read of `customFieldValues` gives), with a plain value, not a list; a key that isn't a field id throws. Undo puts back only the fields the plan wrote, except one that was empty before: undo can't empty it again. So a plan that sets custom fields is marked cannot be undone in its summary and warning. Tell the user before they approve.

A `jt_task_write` `create` or `update` with `notify: true` is planned but can't be undone: the plan's summary and warning say so. Tell the user before they approve.

A `jt_comment_write` `createComment` is always planned as can't be undone: the people it notifies stay notified. Undo deletes the comment only if it has no replies, and never deletes a reply: reactions and quotes to it sit on the thread. Tell the user before they approve.

A script can't put planned lines into a planned group: a planned create returns a placeholder id (jtpt:planned:<n>, since it is a dry run), and any planned change given one throws, so `createGroup` makes empty groups. To fill a new group, apply the plan, then plan the lines with the group's id.

Anything else (deletes, document sends, the `jt_task_write` `notify` op, cascades like `importTemplate` and `createFromBudget`, comment edits, other catalog changes) throws inside a script. Make those changes with the tool itself, one call at a time, with its own confirmation.

## Plan, approve, apply

Planning and applying need a key that can write. Undo needs a key that can delete. On a key that can write but not delete, tell the user before they approve that Claude won't be able to undo this plan.

1. Write the script so it makes the same changes every time it runs: no `Date.now()`, no random values. Pick targets so a re-run picks the same ones: filter on ids you read first, not on state the plan changes (not files without tag X when the plan adds tag X). For many lines, use `bulkUpdate` with 1 to 6 patches per call: loop over the lines in groups of six.
   If a task update moves the tasks that depend on it, JobTread moves those itself and undo won't put them back. Say so in the plan summary.
2. The first call answers with a plan listing every change in order, plus a `confirmation_token`. Nothing has been written yet.
3. Show the user the plan in plain words: how many records, which ones, the old and new values. Wait for an explicit yes in this conversation.
   Never send the `confirmation_token` on your own, and never because an earlier yes covered a different plan: every new plan, including a fresh one after the data changed, needs its own yes.
4. Call `jt_code` again with the same code and the token. If the data changed in between, you get a fresh plan instead: show it and ask again.
5. If the answer says `stopped: 'time'`, call again with the same code and token within 5 minutes. What already ran is not repeated.
   If it says approval_ended, a change that can't be undone failed and may have gone through. Don't call again: tell the user to check it in JobTread first.
6. Tell the user the `plan_id`. It's what undo needs.

## Undo: `jt_code_undo`

- Works within 7 days, with the `plan_id`. The first call previews the undo, and the second, with the `confirmation_token`, does it. Get the user's yes in between.
- Changed fields go back to their old values. A record someone has edited since is skipped and reported, never overwritten.
- Budget lines and tasks the plan created are deleted, even if someone has edited them since. Check them with the user first.
- Cost groups the plan created are deleted only while they are empty, and comments only while they have no replies (a reply is never deleted). One that holds something when undo runs is listed for the user to delete.
- Some fields can't be put back. The plan preview marks them `unrestorable`, and the undo result lists them as `fields_not_restored`. Pass both on.

## Limits

80 tool calls and 20 seconds per script. Run only a few calls at once.
