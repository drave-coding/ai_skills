---
name: plan
description: Interviews the user about a new feature or change, writes the PRD, and initializes the features/ folder with its README script. Use when the user runs /plan, describes a new feature idea, or asks for a PRD.
---

# Plan (router)

Turns a vague idea into an approved PRD and makes sure `features/` is ready.

## Steps

1. **Preflight.** Confirm the agent instructions file exists. If not, suggest `/setup` and stop. Read it, then read the `rules/` folder.
2. **Grill.** Read `./grill/SKILL.md` and follow it. It returns confirmed answers.
3. **Write the PRD.** Read `./write-prd/SKILL.md` and follow it. It saves `PRD/<feature-name>.md`.
4. **Init features.** Read `./init-features/SKILL.md` and follow it. It creates `PRD/` and `features/README.md` only if missing.
5. **Hand off.** Tell the user the PRD path and that the next step is `/feature-requirement <feature-name>`. If the PRD lists several sub-features, say whether they will share one feature folder or get separate ones, and ask which they prefer.

## Do not
- Do not create individual feature folders here. That is `/feature-requirement`.
- Do not write code.
- Do not skip the grill, even if the request looks clear.