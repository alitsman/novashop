---
name: jira-comment
description: Format for every comment the agent posts on a Jira issue (proposal, questions, reply, final check, correction), with a collapsed Agent checkpoint block. Use before writing any Jira comment.
---

# Jira comment format

## Structure

When you post a Jira comment, use this structure. Post no more than one comment per run.

1. Header: the comment type, for example "Proposal v3", "Questions", "Reply", "Final check passed", "Final check failed", "Stop", "Correction". Use "Proposal vN" only when the comment contains the whole current Stories list.
2. Reply line, when you reply to a specific comment:
   - A real Jira mention of that comment's author (use the account ID from that comment, never plain "@" text).
   - A link to that comment with the short text "<KEY> comment <ID>". Address format, verified on this site: `https://<site>/jira/browse/<KEY>?focusedCommentId=<ID>`.
   - Reply to the comment you are answering, not automatically to the latest one in the feed.
3. Body for the human: short and to the point. While the list "Agreed, not yet in the description" is not empty, show it in the body.
4. A collapsed expand block titled "Agent checkpoint vN - technical context".
   - Post the whole comment with `contentFormat: html`. Markdown cannot carry an expand block.
   - Expand block syntax, verified on this site: `<details><summary>Agent checkpoint vN - technical context</summary> ... </details>`

## Checkpoint fields

- Decisions and sources:
  - For each decision or finding taken from a comment, record:
    - ID.
    - Status: `active`, `superseded`, or `needs revalidation`.
    - Source comment ID.
    - Author account ID.
    - Exact quote from the comment on which the decision or finding is based.
    - Comment's `updated` value, or `not edited`.
  - For a superseded decision or finding, also record:
    - Replacing comment ID.
    - Exact quote from the replacing comment.
  - Keep the original source for traceability.
- Open questions: ID, one line each, blocking or not.
- Current proposal: Proposal ID, the ID of the comment where it was published, and the whole Stories list S1...Sn. If the Proposal is in this comment, write "this comment": the real ID is known only after posting, so the next checkpoint records it.
- Proposed description edits: number and status (`open`, `applied`, `skipped`).
- Agreed, not yet in the description: one line each.
- Changed since the previous version.
- Input snapshot: what you actually read, taken when you read it, not when you post the comment. The `updated` values of source comments are in "Decisions and sources".
  - Changelog position: how many changelog entries of the issue are already processed.
  - Last processed comment: ID and time.
  - Repo commit: output of `git rev-parse HEAD`, and whether there are uncommitted changes.
- Checked scope: folders and files you read, searches you ran.

## Final check passed: extra fields

- Approved Proposal ID, the ID of the comment where it was published, and its Stories S1...Sn.
- Approved description: its exact current text.
- After a restore from Reopen: the ID of the previous approved Proposal it repeats.
- Input snapshot, as above.

## Rules

- Never edit or delete existing comments. Corrections go in a new comment.
- The checkpoint must keep all previously approved decisions and unresolved questions. Never replace them with only the latest run's findings.
- No secrets, tokens or personal data in a comment or checkpoint. Jira notifications show the checkpoint text.
- If the tool cannot make a real mention, a link or an expand block, stop and say so. Do not fake them with plain text.
