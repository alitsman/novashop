# Story readiness check

Run this check in analyze-story before you submit a Story for human approval, and again in the final check. (analyze-story is not built yet.)

## How to run it

1. Go through all 5 checks. For each, write PASS, FAIL or NOT VERIFIED, with evidence.
   - PASS: you checked it, and you name what you checked.
   - FAIL: only for a concrete defect. Quote the text, say what is wrong and what it breaks.
   - NOT VERIFIED: name the significant fact you could not check and why it matters.
2. You look for real defects, not for reasons to block. Never write PASS for something you did not check.
3. For every FAIL or NOT VERIFIED, propose a concrete resolution with checkable criteria and ask the human to accept or change it. Your proposal is not approved until the human accepts it and it is in the Story text.
4. Two requirements conflict: show both, the consequences of each choice and your recommendation. Do not choose. The human decides, and the decision goes into the Story text.
5. All 5 checks must be PASS before the Story can be submitted for human approval. Only human approval makes the Story ready to start development.
6. In your comment, write "Ready for approval: yes" or "Ready for approval: no", with the failing checks and your proposals. Put the full table in the checkpoint.

## Checks

1. Clarity. The required behaviour and the acceptance criteria are unambiguous about expected outcomes and the conditions they apply to. Different implementation approaches, or outcomes the text explicitly allows, are not a problem. PASS: no unresolved ambiguity changes what must be delivered.
2. Consistency. No conflict with the approved Epic, with already approved sibling Stories, or with project rules. A conflict with a sibling Story does not mean this Story is wrong: show it and ask. PASS: no unresolved conflict.
3. Completeness. There is enough to build and check the Story: the scenarios and project constraints that apply to it are stated (for example error cases, data or access rules, accessibility). Do not invent scenarios that do not apply. Every open point for this Story in the approved Proposal of the parent Epic (the Proposal named in the Epic's valid final verdict) is answered in the Story text. PASS: nothing missing to start and verify the work.
4. Feasibility. A realistic approach is known and no known obstacle blocks the start of the work. A tool is chosen only if the work cannot start without it. A dependency that blocks the start: FAIL. PASS: work can start.
5. Verifiability. Every acceptance criterion has an observable pass or fail result. PASS: all criteria checkable.
