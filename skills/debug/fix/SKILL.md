---
name: debug-fix
description: Finds the root cause from the problem brief, proposes a fix, applies it after user approval, and retests. Sub-skill of debug. Read only when debug tells you to.
---

# Debug: Fix

**Input:** the problem brief from `gather-context`.
**Output:** an approved fix applied and verified, with a note in the related log.

## Steps

1. **Find the root cause.** Trace from the symptom to the underlying cause. Fix the cause, not the symptom. State the cause in one or two plain sentences and show the evidence (code lines, logs, a failing test).

2. **Propose the fix.** Show:
   - The change in plain words, with files and lines
   - Why it fixes the root cause
   - Risks and what else might be affected
   - A regression test to add or run

   If there are several reasonable fixes, give 2-3 options with a recommendation. Follow `rules/reuse.md` (use existing code, wrap rather than modify shared code) and `rules/no-overcomplication.md` (the smallest fix that works).

3. **Wait for approval.** Do not edit any file until the user says yes. If the user declines, ask what they prefer.

4. **Apply.** Make only the approved change. If you discover the fix needs more than approved, stop and ask again.

5. **Retest.**
   - Run the reproduction steps, then the relevant tests, then a quick check of the neighboring behavior.
   - Report the results honestly. If the bug is still there, go back to step 1 with the new evidence. Do not stack guesses.

6. **Record.**
   - If the bug came from a feature phase, add a line to that phase's `## Log`: what broke, the cause, the fix, the date.
   - If the fix changed behavior that is written in a spec, tell the user and suggest `/sync` or `/feature-requirement`.

## Done when
The user approved the fix, the original problem no longer reproduces, related tests pass, and the record is written.