---
name: phase-creation
description: Splits a feature's specs into small, independently testable phase files after asking the user how to divide the work. Use when the user runs /phase-creation <feature-name> or has finished specs and needs phases.
---

# Phase Creation

Invoked as `/phase-creation <feature-name>`.

**Input:** `features/<feature-name>/specs/*` (three files).
**Output:** `features/<feature-name>/phases/phase-NN.md` files and an updated feature README.

## Steps

1. **Preflight.**
   - Read the agent instructions file and `rules/`.
   - Read `features/README.md` (Step 2 is the script for this skill) and `features/<feature-name>/README.md`.
   - Confirm the three spec files exist. If not, suggest `/feature-requirement <feature-name>` and stop.
   - If `phases/` already has files, ask: resume, add phases, or replace. Never overwrite phases marked `in-progress` or `done` without explicit approval.

2. **Read the specs.** Read `requirements.md`, `investigation.md`, and `implementation.md`. Use `implementation.md` (changes by area, files, test plan) as the main source of tasks.

3. **Ask how to split.** Offer options with a recommendation, based on the feature:
   - By layer (db, then backend, then frontend)
   - By sub-feature or user flow (vertical slices)
   - By risk (risky or uncertain parts first)
   - Custom (the user describes it)

   Also ask about preferred phase size if unclear. Prefer phases small enough to build and test in one sitting.

4. **Propose the phase plan.** Before writing files, show a short table: Phase | Title | Goal | Depends on. Check that:
   - Every requirement (FR ID) is covered by at least one phase.
   - Every file in `implementation.md` belongs to a phase.
   - Each phase can be tested on its own.
   - No phase adds anything the specs did not justify.

   Get approval or apply the user's changes.

5. **Write the phase files** (`phases/phase-01.md`, `phase-02.md`, ...) from the template below. Rules:
   - Tasks are concrete and small, with file paths.
   - Reuse notes come from `investigation.md` (what to reuse, what to wrap). Never tell a phase to rewrite something the investigation marked reuse or wrapper.
   - Test steps are specific and runnable, tied to acceptance criteria.
   - `Status: todo` for every phase.

6. **Update the feature README.**
   - Set `Status: phases-ready`.
   - Fill the Files table with one specific line per phase file.
   - Fill the Phases table (Phase | Title | Status).
   - Refresh `Last synced`.
   - Check that all paths exist.

7. **Hand off.** Tell the user the next step is `/implementation <feature-name>`.

## Template

````
# Phase NN: <Title>

- Status: todo
- Depends on: <phase or none>

## Goal
<one sentence>

## Scope
- Areas/files:

## Tasks
- [ ]
- [ ]

## Reuse notes
<what to reuse or wrap here, from investigation.md>

## Test steps
- [ ]
- [ ]

## Done when
-

## Log
<!-- Filled by /implementation: what changed, test results, user approval -->
````

## Do not
- Do not write code.
- Do not change the spec files. If a spec looks wrong, ask the user and suggest `/feature-requirement`.
- Do not create phases the user has not approved in the plan.