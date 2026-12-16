---
name: jobtread-job-messages
description: Use when the user wants to post, reply to, pin, edit or delete a JobTread message or comment - on a job, task, document, daily log or file, or as a company-wide direct message - or wants help wording a message to a customer, a Vendor or the team.
---

# Job messages and comments

Messages go through `jt_comment_write`. Anything you post appears in JobTread straight away, from the JobTread account this connection acts as.

## Who will see it

Visibility is the part people get wrong, and a customer can't unread a message.

- Set it on purpose: `isVisibleToAll`, or one or more of `isVisibleToCustomerRoles`, `isVisibleToInternalRoles` and `isVisibleToVendorRoles`.
- Make a message visible to a customer or a Vendor only when the user says so.
- Before posting, tell the user in one line who will see it ("Internal team only", "Customer and team").
- Keep cost, markup, margin and other internal figures out of anything a customer or Vendor can see.

## Posting

- Draft the message, show it, and post only after the user says yes. Post their words, not your rewrite, unless they asked for a rewrite.
- `createComment` needs `targetType` (`job`, `task`, `document`, `dailyLog`, `file`, `account`, `timeEntry`, `organization`), `targetId` and `message`. `name` is an optional subject line.
- A reply needs only `parentCommentId` and `message`.
- `assignees` tags people, so they get notified. Tag only the people the user named.
- To attach a file, upload it first and pass `files: [{ uploadRequestId }]`.
- A company-wide direct message, not tied to a job, uses `targetType: "organization"`.

## Changing and deleting

`updateComment` edits the text or the pin. `deleteComment` (needs a key that can delete) removes it, and its replies too unless you pass `preserveChildren: true`. Like any delete, it needs the user's yes, and the user should know whether the replies go with it.
