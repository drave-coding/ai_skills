---
name: feature-requirement
description: Creates one feature folder with its three spec files (requirements, investigation, implementation) and the feature README, following the script in features/README.md. Use when the user runs /feature-requirement <feature-name> or has an approved PRD and needs specs.
---

# Feature Requirement (router)

Invoked as `/feature-requirement <feature-name>`.

## Steps

1. **Preflight.**
   - Read the agent instructions file and `rules/`.
   - Confirm `PRD/<feature-name>.md` exists. If not, suggest `/plan` and stop. If the PRD is still `draft`, ask the user whether to continue anyway.
   - Confirm `features/README.md` exists. If not, run `/plan`'s `init-features` step first (`../plan/init-features/SKILL.md`).
   - Read `features/README.md`. It is the script for this skill.
2. **Create the folder.** `features/<feature-name>/specs/` (or `features/<group>/<feature-name>/specs/` if the user wants grouping). If it already exists, ask: resume, overwrite, or stop. Do not create `phases/` here.
3. **Run the sub-skills in order.** Read each one only when you reach it:
   1. `./requirements/SKILL.md`
   2. `./investigation/SKILL.md`
   3. `./implementation-spec/SKILL.md`
   4. `./feature-readme/SKILL.md`

   Carry between them: feature name, feature path, PRD path, answered questions.
4. **Ask on doubt.** Any sub-skill may pause to ask the user. Record answers in the spec where they matter.
5. **Hand off.** Tell the user the feature is at `Status: requirements` and the next step is `/phase-creation <feature-name>`.

## Do not
- Do not write code.
- Do not create phase files.
- Do not skip `investigation`, even for small features.