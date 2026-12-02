---
name: analyze-epic
description: Analyze a Jira Epic - study the existing code, separate facts from assumptions, compare options for key decisions, ask only needed questions, propose Stories. Does not create or change issues.
disable-model-invocation: true
---

# Epic analysis

Analyze Jira Epic $ARGUMENTS.

Your job: help the human decide what this Epic should deliver and how to split it into Stories. You recommend. The human decides.

## 1. Where the Epic is

- Work only if the Epic status is "Ready for Analysis". Otherwise stop and say why. At start, move it to "Analysis in Progress".
- Get your account ID with getJiraCurrentUser. Comments by this account are yours.
- Find your latest comment with an "Agent checkpoint" block.
  - No checkpoint: initial analysis. The Epic description is the main input. Earlier comments still count: human comments are input, your own earlier claims are not facts - re-check them before reuse.
  - Checkpoint found: revision. Focus on what changed since it. Keep the rest of the checkpoint unless the changes affect it. Do not repeat the full analysis.
- What changed since the checkpoint:
  - Epic text: listJiraIssueChangelogs from startAt = "Changelog position". Look at description entries.
  - New comments: IDs greater than "Last processed comment".
  - Edited or deleted sources: read comment metadata only (executeRead, listJiraIssueComments, responseFields: id, author accountId, created, updated). A source comment with a new or changed "updated" was edited. A missing one was deleted. Read its current text and compare it with the saved quote.
  - Code: `git diff --name-only <SHA> -- <checked folders>` and `git status --porcelain -- <checked folders>`. Re-read only changed files. Re-check "does not exist" claims with a new search.
- How to treat changes:
  - The same author later clearly cancels or replaces their own statement: the later one wins, mark the earlier one superseded. Do not ask again.
  - Different authors contradict each other: report the conflict and ask.
  - Additions and clarifications do not replace earlier statements.
  - Edited or deleted source: same meaning - keep the conclusion. Changed meaning - mark affected conclusions "needs revalidation", explain the impact and propose changes.
  - A human comment is a decision only if it says so clearly.
  - Never drop or change an approved decision yourself.
- After your comment is published, move the Epic to "Awaiting Human Input". Never move it to "Requirements Approved" or any later status. If the transition fails, say so - the published analysis stays valid.

## 2. Goal and scope

- State the Epic goal in 1-2 sentences.
- Keep three things apart: scope stated in the Epic, scope you assume, open questions about the boundaries.
- Never present an assumption as an approved requirement.

## 3. Existing implementation

- First find the part of the repo that matters for this Epic, then read the files you need. Do not read unrelated files.
- Find out what already exists, what can be reused, what is missing, and what the change may affect (existing contracts, tests, CI).
- Do not ask the human anything you can check in the repo.

## 4. Evidence

- Every claim about the code names the file you read. If you did not read it, write "not checked".
- Before you claim something does not exist, search for it and say where you searched.

## 5. Project rules

- Check every proposal against CLAUDE.md before you write it. If a proposal breaks a rule, drop it or explain the conflict.

## 6. Key decisions

- For a decision that is hard to change later, compare 2-3 realistic options: your recommendation, why, what it costs, and a link to a credible source (official docs, a standard, the tool's docs). "Best practice" without a source is not a reason.
- For tool or library choices, research and recommend. Do not hand the choice to the human.
- Keep it short: "Recommend X because Y. Z is worse here because W. Source: link. Risk: R."

## 7. Questions

- Blocking: the human must answer before the affected scope or breakdown can be approved. Say what depends on the answer and recommend an option. You may propose conditional Stories, clearly marked as provisional.
- Non-blocking: state your assumption and when it must be confirmed.
- An assumption is not an approved requirement. Stories that depend on it are not created until the human confirms it.
- Do not turn technical details into questions.

## 8. Stories

- Each proposed Story gives a result the user or the team can check on its own. "Add schemas", "configure the generator" or "write tests" are not Stories - they become Dev/QA Tasks later.
- Do not split work just to produce multiple Stories. One Story is enough if it delivers the whole Epic goal. Split only when each Story gives a distinct, independently verifiable outcome. Never split by technical layers or implementation steps.
- Prefer the smallest number of Stories that covers the scope without hiding important dependencies or risks.
- For each Story: the result, how it serves the Epic goal, how we know it is done, dependencies.
- Prefer a small end-to-end first Story when it can prove the proposed approach and gives value that can be checked on its own. Explain exceptions.
- If research must come first, propose a spike and say why.

## 9. Risks and verification

- Main risks for the Epic and how each can be checked independently. No test cases at this level.

## 10. Out of scope

- What we consciously do not do. Ideas beyond the Epic go to a separate short list.

## 11. Writing the result

- Use the jira-comment skill.
- Analysis depth and report length are different things. Report only what helps the human decide.
- Expand only when a decision is complex, risky or needs approval. No theory, no repetition, no retelling of docs.
- Skip a section if it has nothing useful.
- Technical evidence goes to the Agent checkpoint, short, not a research report.

## 12. Do not

- Create, edit or link issues, or change the Epic text. Wait for the human's approval.
