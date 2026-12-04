# Agent Instructions

Read this file first on every task.

## Project summary
<!-- One short paragraph: what the app is, stack, how it is structured. Filled by /setup, refreshed by /sync -->
- Type: <fullstack | backend | frontend | library | other>
- Stack: <languages, frameworks, DB>
- Entry points: <paths>

## Always read
1. `rules/` : behavior rules that apply to every task.
2. `instructions/global.md` : project-wide conventions.
3. The domain file for the task (`frontend.md`, `backend.md`, `db.md`, `flow.md`).

## Where things live
- `PRD/` : product requirement docs, one per feature.
- `features/README.md` : the script for building feature folders. Read before creating any feature.
- `features/<name>/README.md` : read first when working on a feature. It explains every spec and phase file.
- `.agent/skills/` : skills. Check here before starting work.

## Skills (check which applies before acting)
| Situation | Skill |
|---|---|
| New project / no agent folder | `/setup` |
| Docs look outdated, new commits | `/sync` |
| New feature idea | `/plan` |
| PRD exists, need specs | `/feature-requirement` |
| Specs exist, need phases | `/phase-creation` |
| Phases exist, build them | `/implementation` |
| Feature built, check it | `/verify-test` |
| Something is broken | `/debug` |

## Hard rules (summary; full text in `rules/`)
- Search for existing code before writing new code. Reuse it.
- If an existing piece needs a small change, wrap it. Do not copy or rewrite it.
- Do not overcomplicate. Pick the simplest thing that meets the requirement.
- If a decision is ambiguous, ask the user. Do not guess.
- Ask permission before reading or writing outside the task scope, and before moving to the next phase.