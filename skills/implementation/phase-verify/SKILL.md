---
name: implementation-phase-verify
description: Tests one just-built phase against its test steps and done-when criteria, then asks the user for approval before marking it done. Sub-skill of implementation. Read only when implementation tells you to.
---

# Implementation: Phase Verify

**Input:** the phase file just built.
**Output:** test results in the phase Log, and the phase marked `done` only after the user says yes.

This checks one phase only. The whole-feature check is `/verify-test`.

## Steps

1. **Read the test steps** and the `Done when` list in the phase file. Add any acceptance criteria from `requirements.md` that this phase covers.

2. **Ask permission to run tests.** List the commands or manual checks you will run. Wait for approval.

3. **Run the tests.**
   - Run the project's automated tests relevant to this phase (command from `instructions/global.md`).
   - Run each test step in the phase file. For checks you cannot run yourself (UI, manual flows), give the user exact steps and ask for the result.
   - Check off each passed test step (`- [x]`).

4. **Report.** Show a short table: Test step | Result | Notes. State plainly what passed, failed, or could not be checked.

5. **If anything failed:**
   - Do not mark the phase done.
   - Give a likely cause if obvious and ask the user: fix now in this phase, or use `/debug`.
   - After a fix, run this skill again from step 3.

6. **Ask for approval.** Ask: "Phase NN passed. Mark it done and move to the next phase?" Wait for an explicit yes.

7. **On yes:** set `Status: done`, tick the `Done when` items, and append to the Log: test results and "approved by user" with the date.
   **On no:** record the user's reason in the Log, keep `Status: in-progress`, and ask what to change.

## Done when
The phase is `done` with the user's yes recorded, or it stays `in-progress` with the reason logged.