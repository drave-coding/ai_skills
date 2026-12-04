---
name: implementation
description: Implements a feature one phase at a time, testing each phase and getting the user's approval before moving on. Use when the user runs /implementation <feature-name> or has phase files ready to build.
---

# Implementation (router and loop)

Invoked as `/implementation <feature-name>`.

## Steps

1. **Preflight.**
   - Read the agent instructions file and `rules/`.
   - Read `features/<feature-name>/README.md`. If `Status` is `requirements` or phases are missing, suggest `/phase-creation <feature-name>` and stop.
   - Read the relevant domain instruction files for the areas being touched.

2. **Pick the phase.** Choose the first phase that is `in-progress`, else the first `todo` whose dependencies are `done`. Tell the user which phase and ask to confirm (or to pick another).

3. **Run the loop for that phase.** Read each sub-skill only when you reach it:
   1. `./phase-implementation/SKILL.md` : build the phase.
   2. `./phase-verify/SKILL.md` : test the phase and get the user's yes.

4. **Gate.** Move to the next phase only after `phase-verify` ends with the user's explicit yes and the phase is marked `done`. If the user says no or the test fails, stay on the same phase (suggest `/debug` if the cause is not obvious).

5. **Update status.** After each gate, update the feature README: the Phases table, and `Status: implementing (phase N)` where N is the phase just worked on.

6. **Repeat** from step 2 until all phases are `done`.

7. **Hand off.** When all phases are done, tell the user the next step is `/verify-test <feature-name>`. Also suggest `/sync` if the work changed shared code, tables, or flows.

## Do not
- Do not start the next phase without the user's yes.
- Do not work on more than one phase at a time.
- Do not skip the test step.
- Do not change specs silently. If a spec is wrong, stop and ask.