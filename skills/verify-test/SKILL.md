---
name: verify-test
description: Verifies the whole implemented feature against the PRD, requirements, investigation, and implementation spec, and produces a pass/fail report. Use when the user runs /verify-test <feature-name> or after all phases are done.
---

# Verify Test

Invoked as `/verify-test <feature-name>`.

**Input:** `PRD/<feature-name>.md` and `features/<feature-name>/` (specs and phases).
**Output:** a verification report, and `Status: verified` only if everything passes and the user approves.

This checks the whole feature. Per-phase checks already happened in `/implementation`.

## Steps

1. **Preflight.**
   - Read the agent instructions file and `rules/`.
   - Read the feature README. If any phase is not `done`, tell the user and ask whether to continue anyway or finish `/implementation` first.
   - Read the PRD and `specs/requirements.md`.

2. **Ask permission** to run tests and read the code involved. List what you will run.

3. **Requirements check.** For each FR (and its acceptance criteria), find the code that implements it and run or review the matching test. Mark Pass, Fail, or Not verifiable (explain why).

4. **PRD check.** Compare against the PRD: goals met, non-goals respected, non-functional requirements (performance, security, accessibility) addressed, success metrics measurable. Flag any PRD item with no matching implementation.

5. **Reuse check.** Compare the code with `investigation.md`:
   - Items marked reuse are actually reused, not copied.
   - Wrappers exist and the originals are unchanged (check the diff).
   - No duplicate of existing code was introduced.
   - Nothing over-engineered (see `rules/no-overcomplication.md`).

6. **Spec drift check.** Compare the built result with `implementation.md`: files, contracts, and test plan. List differences and whether each is acceptable.

7. **Regression check.** Run the full test suite (command from `instructions/global.md`). Report new failures. Check that the flows listed in `investigation.md` still work.

8. **Report.** Show:
   - Overall result: Pass, Pass with notes, or Fail
   - Requirements table: ID | Result | Evidence
   - PRD gaps
   - Reuse violations
   - Spec drift
   - Test results and regressions
   - Recommended actions

   Ask the user whether to save it as `features/<feature-name>/verification.md`.

9. **Decide.**
   - All pass and the user approves: set the feature README `Status: verified`.
   - Failures: do not set verified. For each issue, propose the fix path (`/debug`, a new phase via `/phase-creation`, or a spec change via `/feature-requirement`) and let the user choose.

10. **Hand off.** Suggest `/sync` so the docs match the finished feature.

## Do not
- Do not fix issues here. Report them and let the user pick the path.
- Do not mark `verified` while anything fails or the user has not approved.