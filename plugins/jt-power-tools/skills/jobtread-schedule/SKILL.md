---
name: jobtread-schedule
description: Use when the user asks what's overdue or coming up, who is working on what, or wants to create, move, assign or complete JobTread tasks and to-dos, log time, or add a daily log to a job.
---

# Schedule, tasks, time and daily logs

## Read

- `jt_schedule_context`: org-wide by default, or one job with `jobId`. Sections: `tasks`, `overdue` (open tasks past due, grouped by assignee), `upcoming` (next 14 days), `timeEntries`, `dailyLogs`.
- An open task is one that isn't completed. Don't count open tasks by `progress`: a task nobody started has no progress at all, so `progress < 1` misses it.

## Tasks: `jt_task_write`

- `create` and `update`. Dates are `YYYY-MM-DD`, times `HH:MM`, `progress` is 0 to 100.
- Assign by membership id (`assignees: [{ membershipId }]`). Get the ids from `jt_org_context` with `include: ["members"]`, at a depth other than summary (summary only counts them). Don't guess them from names.
- `dependsOnTasks` and `dependentTasks` replace the whole list. Read the current links first and send all of them, or you remove the ones you left out.
- Linked to-do (due N work days after a schedule task starts or ends): `update` or `create` with `isToDo: true` and `linkTo: { taskId, anchor: "start" | "end", workDays }`. It works out the date on the org's work calendar, keeps the to-do's other dependencies, and replaces any link it already has to a schedule task. Don't send `dependsOnTasks` for this. Sending `linkTo` as null removes the to-do's locked link and keeps its date and other dependencies. A to-do follows its schedule task only when that task is moved with `updateDependentTasks: true`.
- `notify` sends people a notification. Use it only when the user asks to notify someone.
- `importTemplate` copies a task template into a job. `createFromBudget` builds tasks from the job's budget.
- Moving many tasks at once is a job for a `jt_code` script (see the jobtread-bulk-changes skill).

## Time entries: `jt_time_entry_write`

- `createTimeEntry` needs `jobId` and `startedAt` (ISO 8601). Leave out `endedAt` to start a running timer. `updateTimeEntry` with `endNow: true` stops it.
- A cost item on a time entry must have a cost type that tracks time.

## Daily logs: `jt_daily_log_write`

- `createDailyLog` needs `jobId` and `date` (`YYYY-MM-DD`). Write what the user told you happened, in their words. Don't pad it.
