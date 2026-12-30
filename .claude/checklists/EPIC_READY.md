# Epic readiness check

Run this check in analyze-epic on your draft Proposal before you publish it, and again in the final check on the approved Proposal and the current description.

## How to run it

1. Go through all 6 checks. For each, write PASS, FAIL or NOT VERIFIED, with evidence.
   - PASS: you checked it, and you name what you checked.
   - FAIL: only for a concrete defect. Quote the text, say what is wrong and what it breaks.
   - NOT VERIFIED: name the significant fact you could not check and why it matters.
2. You look for real defects, not for reasons to block. Never write PASS for something you did not check.
3. If you can fix a defect yourself with a concrete, checkable requirement that contradicts no human statement, add it to the draft as an R marked "agent proposal" and check again. Example: "'Reliable' means: the check fails on a deliberately introduced contract mismatch, passes on a correct contract, and an infrastructure error is never reported as a pass." The human accepts it by approving the Proposal.
4. If you cannot fix it yourself (the human's information is missing, human statements conflict, or feasibility depends on a fact you cannot check), it stays FAIL or NOT VERIFIED and becomes a question. Two conflicting requirements: show both, the consequences of each choice and your recommendation. Do not choose.
5. Publish the Proposal only if all 6 checks are PASS. Otherwise post Questions. "Ready for approval" means ready for the human's decision, not approved.
6. Put the full table in the checkpoint.

## Checks

1. Clarity. Read each R: could two readers expect different observable results from it? Different ways to implement the same result are not a problem. Words like "reliable", "fast" or "easy to use" are a signal: check that the R says what they mean here. One term means one thing everywhere. PASS: no R allows two different observable results.
2. Consistency. Compare the R with each other, with the description, with human decisions in comments, with CLAUDE.md and with the constraints of the existing system (stack, data, security, project rules). A difference from today's behaviour is not a conflict: it is the change the Epic asks for. PASS: no unresolved conflict, and no R contradicts the description or a human decision.
3. Completeness. It is clear what must change. Exclusions are needed only if they were discussed or the scope boundary is unclear without them; a missing "out of scope" is not a defect by itself. No decision is missing without which the scope, the constraints, the feasibility or the Story boundaries cannot be agreed. A decision may wait for Story analysis only if the Epic can be approved without it. No "TBD"; every R states its content in full, not "as agreed". PASS: nothing missing at this level.
4. Feasibility. Check significant unknowns in the code or in sources you open in this run. A concrete obstacle: FAIL. Whether the requirement can be met at all depends on a fact you could not check: NOT VERIFIED. A confirmed realistic way is enough for PASS; ordinary engineering questions that remain do not block. A named tool or library is not required unless the whole Epic depends on it. PASS: a realistic way exists and no known obstacle blocks it.
5. Verifiability. For each R and each Story result, name the observable result that shows it is done. No test cases. PASS: every result can be told done or not done.
6. Coverage.
   - Every part of the described scope and every human decision is an R or an exclusion the human decided. Never drop part of the scope through an assumption: changing the scope is the human's decision, so ask.
   - Every R has a source.
   - Every R is covered by Stories, or, for a constraint, by the check that verifies it. Partial coverage names the part, and the parts together cover the whole R.
   - Every Story has boundaries. A shared constraint may be covered by several Stories, each in its own context. When an R is split into parts, the parts together cover the whole R and no work is done twice without a reason.
   - After the first approval, no R or S number is reused or moved to a different requirement or Story.
     PASS: all of the above.
