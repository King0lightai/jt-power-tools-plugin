# JT Power Tools for Claude

Connect Claude to your JobTread account. This plugin adds two things:

- **The JT Power Tools connector** (`https://mcp.jtpowertools.com/mcp`): the tools Claude uses to read and change jobs, budgets, schedules, documents and messages in JobTread.
- **Skills**: short guides that show Claude how to use those tools well, such as checking a budget line before changing it, showing you every change before it's made, and asking before anything reaches a customer.

## What the connector's tools can do

The connector reads your JobTread account, and it can also change it. Besides creating and editing records, some tools take actions that reach other people, remove data or change who can see what. Here is each one, in plain words.

- **Create and change.** `jt_job_write`, `jt_task_write`, `jt_budget_write`, `jt_document_write`, `jt_daily_log_write`, `jt_time_entry_write`, `jt_comment_write`, `jt_contact_write` and `jt_catalog_write` create and edit jobs, tasks, budgets, documents, daily logs, time entries, messages, contacts and catalog settings in JobTread. `jt_files` uploads files and plans and makes PDFs. `jt_notes`, `jt_team_notebooks` and `jt_org_profile` save notes, team notebook pages and the assistant's company profile in JT Power Tools. `jt_brain` proposes changes to your company brain, which a person approves in the portal before they apply.
- **Send.** `jt_document_write` emails estimates, invoices and other documents to their recipients. `jt_comment_write` posts job messages, which customers and Vendors see when the message is shared with them. `jt_email` posts a job's inbound email onto the job as a message, shared with the team, customers or everyone as you choose, and can be set to post every inbound email automatically. `jt_task_write` sends task notifications to the people assigned. `jt_webhook_write` sets up and removes webhooks that send JobTread events to a web address you choose.
- **Publish.** `jt_tweaks` creates, changes and withdraws company tweaks (changes to how JobTread looks), which reach everyone in your company who has them on. `jt_workflow_write` creates and changes JobTread workflows (automations), and can start, rerun or cancel a run. `jt_dashboard_write` and `jt_data_view_write` create and change shared dashboards and data views. `jt_forms` creates forms and sends form requests, and `jt_pt_forms` creates, changes and archives the company's form templates. `jt_app_publish`, offered only to pilot companies and only to an owner or admin, publishes a small web app the company opens from the JT Power Tools portal; a new app stays a draft until an admin approves it there.
- **Delete.** Most write tools can delete what they manage: jobs and job areas, tasks, budget lines, groups and selections, documents, document templates and selection assignments, payments, comments, daily logs, time entries, contacts, customer and Vendor accounts, locations, files, file tags and plans, cost codes, cost types, units, cost group templates, custom fields, task types and task templates, forms and form submissions, dashboards and data views, workflows, webhooks and team notebook pages. `jt_catalog_write` can re-link a template row, which deletes the old row after making its copy. `jt_org_profile` removes profile records and files. `jt_bills_inbox` can reject an emailed bill, and `jt_email` can replace a job's email address so the old one stops working. `jt_code_undo` reverses a script's changes, deleting what it created.
- **Pay.** `jt_document_write` records payments on invoices and bills and links or unlinks them. It only records a payment in JobTread: it never moves money, charges a card or pays anyone. `jt_bills_inbox` approves an emailed bill into JobTread.
- **Change access.** `jt_contact_write` gives or takes away a customer's or Vendor's access to a job, document, file, comment or daily log in JobTread's customer and Vendor portals. `jt_document_write` adds and removes a document's recipients. `jt_email` turns a job's inbound email address on or off and changes its name, and `jt_bills_inbox` adds approved bill senders. `jt_files` can make a signed link that lets a JobTread query run later without signing in.
- **Delegate.** On Assistant plans, `jt_agent` hands a task to the Power Tools assistant, which uses these same tools on your behalf. `jt_code` runs a short script that calls these tools; a change made inside a script is only previewed until you approve it.

**What keeps this in check:**

- Every delete asks you to confirm before it runs. So do revoking access, removing a document recipient, approving or rejecting a bill, posting an email to a job and replacing a job's email address.
- Sending a document, posting a message, sending a notification and the other changes above don't ask again on their own, so the skills have Claude show you what it will do and wait for your go-ahead before anything reaches a customer or Vendor.
- Your company admin sets each AI key to read, write or delete. A read key can't change your JobTread data, and only a delete key can delete.
- When you connect with your own JobTread sign-in, JobTread's role rules for your login apply too.
- The skills never widen any of this.

## Getting started

1. Install the plugin. In Claude Code: `/plugin install jt-power-tools --marketplace King0lightai/jt-power-tools-plugin`
2. Open its Connectors tab and connect **JT Power Tools**. Sign in with your JT Power Tools account and pick your JobTread company. In Claude Code, run `/mcp` and sign in to `jobtread`.
3. Ask Claude something about a job.

You need a JT Power Tools plan that includes AI connections (Power User or above). What Claude can do is set by your company admin's AI key level and, when you connect with your own JobTread sign-in, by your JobTread role.

Your company can add its own procedures in the JT Power Tools portal. Claude reads them through the connector, and they take precedence over these skills.

Help: https://jtpowertools.com/support
Privacy: https://jtpowertools.com/privacy/
