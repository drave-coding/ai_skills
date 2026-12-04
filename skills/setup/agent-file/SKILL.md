---
name: setup-agent-file
description: Creates the LLM-specific agent instructions file (CLAUDE.md, copilot-instructions.md, GEMINI.md, or AGENTS.md) that tells the agent what to read and which skills to use. Sub-skill of setup. Read only when setup tells you to.
---

# Setup: Agent File

**Input:** LLM, agent folder, instructions file path, project type, list of instruction files and rule files created.
**Output:** the instructions file at the path chosen by setup.

## Steps

1. Gather the project summary: type, stack, entry points (from the instruction files already written).
2. Write the file from the template below. Replace placeholders. In the "Always read" list, include only the instruction files that actually exist. Use the real agent folder name in all paths.
3. Set `Last synced` to the current git commit hash (short) and date. If there is no git repo, use the date only.
4. Show the file to the user and apply any edits they ask for.

## Template

```
# Agent Instructions
Last synced: <short-commit> (<YYYY-MM-DD>)

Read this file first on every task.

## Project summary
- Type: <fullstack | backend | frontend | library | other>
- Stack: <languages, frameworks, DB>
- Entry points: <paths>

## Always read
1. `<agent-folder>/rules/` : behavior rules for every task.
2. `<agent-folder>/instructions/global.md` : project-wide conventions.
3. The domain file for the task: <list only existing: frontend.md, backend.md, db.md, flow.md>.

## Where things live
- `PRD/` : product requirement docs, one per feature.
- `features/README.md` : script for building feature folders. Read before creating any feature.
- `features/<name>/README.md` : read first when working on a feature. It explains every spec and phase file.
- `<agent-folder>/skills/` : skills. Check here before starting work.

## Skills (check which applies before acting)
| Situation | Skill |
|---|---|
| New project / no agent folder | /setup |
| Docs look outdated, new commits | /sync |
| New feature idea | /plan |
| PRD exists, need specs | /feature-requirement |
| Specs exist, need phases | /phase-creation |
| Phases exist, build them | /implementation |
| Feature built, check it | /verify-test |
| Something is broken | /debug |

## Hard rules (full text in rules/)
- Search for existing code before writing new code. Reuse it.
- If an existing piece needs a small change, wrap it. Do not copy or rewrite it.
- Do not overcomplicate. Pick the simplest thing that meets the requirement.
- If a decision is ambiguous, ask the user. Do not guess.
- Ask permission before reading or writing outside the task scope, and before moving to the next phase.
```

## Done when
The file exists at the correct path for the chosen LLM, all paths in it point to real files, and the user has reviewed it.