# Epic readiness check

Run this check in analyze-epic before you say an Epic is ready for approval, and again in the final check.

## How to run it

1. Go through all 6 checks. For each, write PASS, FAIL or NOT VERIFIED, with evidence.
   - PASS: you checked it, and you name what you checked.
   - FAIL: only for a concrete defect. Quote the text, say what is wrong and what it breaks.
   - NOT VERIFIED: name the significant fact you could not check and why it matters.
2. You look for real defects, not for reasons to block. Never write PASS for something you did not check.
3. For every FAIL or NOT VERIFIED, propose a concrete resolution with checkable criteria. Example: "'Reliable' is not defined. I propose: the check fails on a deliberately introduced contract mismatch, passes on a correct contract, and an infrastructure error is never reported as a pass. Accept or change?" Your proposal is not approved until the human accepts it and it is in the description.
4. Two requirements conflict: show both, the consequences of each choice and your recommendation. Do not choose. The human decides, and the decision goes into the description.
5. The Epic is ready for approval only if all 6 checks are PASS. "Ready for approval" means ready for the human's decision, not approved. It does not replace the approval and final-check rules of the skill.
6. In the Proposal, write "Ready for approval: yes" or "Ready for approval: no", with the failing checks and your proposals. Put the full table in the checkpoint.

## Checks

1. Clarity. Read each requirement: could two readers expect different observable results from it? Different ways to implement the same result are not a problem. Words like "reliable", "fast" or "easy to use" are a signal: check that the text says what they mean here; if it does, they pass. One term means one thing everywhere. PASS: no requirement allows two different observable results.
2. Consistency. Compare the requirements with each other, with CLAUDE.md and with the constraints of the existing system (stack, data, security, project rules). A difference from today's behaviour is not a conflict: it is the change the Epic asks for. PASS: no unresolved conflict.
3. Completeness. It is clear what must change. Exclusions are needed only if they were discussed or the scope boundary is unclear without them; a missing "out of scope" is not a defect by itself. No decision is missing without which the scope, the constraints, the feasibility or the Stories cannot be agreed. A decision may wait for Story analysis only if the Epic can be approved without it. No "TBD", no "as agreed in comments". PASS: nothing missing at this level.
4. Feasibility. Check significant unknowns in the code or in sources you open in this run. A concrete obstacle: FAIL. Whether the requirement can be met at all depends on a fact you could not check: NOT VERIFIED. A confirmed realistic way is enough for PASS; ordinary engineering questions that remain do not block. A named tool or library is not required unless the whole Epic depends on it. PASS: a realistic way exists and no known obstacle blocks it.
5. Verifiability. For each required result, name the observable result that shows it is done. No test cases. PASS: every result can be told done or not done.
6. Coverage. Map every part of the scope to a proposed Story, or, for a constraint, to the check that verifies it. Never drop part of the scope through an assumption: changing the scope is the human's decision, so ask. PASS: every part is covered.
