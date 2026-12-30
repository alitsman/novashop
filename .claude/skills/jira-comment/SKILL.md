---
name: jira-comment
description: Format for every comment the agent posts on a Jira issue (questions, proposal, reply, final check, stop, correction), with a collapsed Agent checkpoint block. Use before writing any Jira comment.
---

# Jira comment format

## Structure

When you post a Jira comment, use this structure. Post no more than one comment per run.

1. Header: the comment type.
   - "Questions": numbered questions Q1...Qn. No Stories table.
   - "Proposal vN": the full standalone proposal (format below). Only when every readiness check is PASS.
   - "Reply": an answer that adds, clarifies or changes nothing normative in the current Proposal. Point to the R or S it relies on. If a Proposal stands, say "Proposal vN stands unchanged" with a link to it.
   - "Final check passed", "Final check failed", "Stop", "Correction".
2. Reply line, when you reply to a specific comment:
   - A real Jira mention of that comment's author (use the account ID from that comment, never plain "@" text).
   - A link to that comment with the short text "<KEY> comment <ID>". Address format, verified on this site: `https://<site>/jira/browse/<KEY>?focusedCommentId=<ID>`.
   - Reply to the comment you are answering, not automatically to the latest one in the feed.
3. Body for the human: short and to the point. Bold (`<strong>`) only what needs the human's decision: each question in Questions; in a Proposal, the agent proposals and challenges put at the top. Nothing else is bold.
4. A collapsed expand block titled "Agent checkpoint vN - technical context".
   - Post the whole comment with `contentFormat: html`. Markdown cannot carry an expand block.
   - Expand block syntax, verified on this site: `<details><summary>Agent checkpoint vN - technical context</summary> ... </details>`

## Proposal vN body

1. Goal: 1-2 sentences.
2. Changes from the previous Proposal: one line each, including changed wording of an existing R or S. Skip for v1.
3. Requirements: R1...Rn, one line or a short paragraph each. Mark your own proposals "(agent proposal)".
4. Stories: a table with columns S, Title, Result, Boundaries, Covers. For partial coverage, name the part: "R2 (login and /me only)".
5. Key decisions, risks, out of scope, notes for Story analysis: only if there is something significant.
6. "Readiness: all 6 checks PASS". The table goes into the checkpoint.
7. A collapsed block "Requirement sources", before the checkpoint. One line per R: a quote from the description; or a comment link and a quote; or "agent proposal: <why>"; or "derived from Rx + Ry".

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
- Questions: number, one line, the comment where it was asked, status `open` or `closed`; for a closed one, the comment ID of the answer.
- Current proposal: Proposal ID, the ID of the comment where it was published, its R numbers and S numbers, and whether the numbers are permanent. If the Proposal is in this comment, write "this comment": the real ID is known only after posting, so the next checkpoint records it.
- Proposed description edits: number and status (`open`, `applied`, `skipped`).
- Readiness table: the 6 EPIC_READY checks with result and evidence, when you ran them.
- Changed since the previous version.
- Input snapshot: the last state you read and took into account. The `updated` values of source comments are in "Decisions and sources".
  - Changelog position: how many changelog entries of the issue are already processed.
  - Last processed comment: ID and time.
  - Repo commit: output of `git rev-parse HEAD`, and whether there are uncommitted changes.
- Checked scope: folders and files you read, searches you ran.
- Reviewer (Proposal only): one line per finding: a short title, and what you changed (R or S) or why you did not.

## Final check passed

Body: a link to the approved Proposal vN and the table of the 6 readiness checks. Do not copy the requirements or the Stories table.

Extra checkpoint fields:

- Approved Proposal ID, the ID of the comment where it was published, and the ID of the approval request comment if it is a Reply.
- Its R numbers and S numbers.
- Approved description: its exact current text.
- After a restore from Reopen: the ID of the previous approved Proposal it repeats.
- Input snapshot, as above.

## Rules

- Never edit or delete existing comments. Corrections go in a new comment.
- The checkpoint must keep all previously approved decisions and unresolved questions. Never replace them with only the latest run's findings.
- No secrets, tokens or personal data in a comment or checkpoint. Jira notifications show the checkpoint text.
- If the tool cannot make a real mention, a link or an expand block, stop and say so. Do not fake them with plain text.
