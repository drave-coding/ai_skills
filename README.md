# Agentic Workflow Kit

Reusable skills plus a reference folder structure for working with AI coding agents.

## Contents

- `skills/` : copy these into any project (e.g. `.claude/skills/`, `.agent/skills/`).
- `dummy_structure/` : reference layout of what a project looks like after setup. This is the living documentation of the workflow. Update it whenever the workflow changes, and update the matching skills too.

## Flow

```
setup ──► plan ──► feature-requirement ──► phase-creation ──► implementation ──► verify-test
                                                                  │                  │
                                                                  └──────► debug ◄───┘

sync: run any time (after new commits, or after verify-test) to refresh md context
```

## Skills

| Skill | Purpose | Output |
|---|---|---|
| `/setup <llm>` | One-time project bootstrap | Agent folder, AGENTS file, instructions, rules |
| `/sync` | Refresh md files to match current code | Updated md files |
| `/plan` | Grill the user, write the PRD, init `features/` | `PRD/<feature>.md`, `features/README.md` |
| `/feature-requirement` | Create one feature's specs | `features/<name>/specs/*`, feature README |
| `/phase-creation` | Split specs into phases | `features/<name>/phases/*` |
| `/implementation` | Build phase by phase with approval gates | Code + updated phase checklists |
| `/verify-test` | Verify the whole feature against PRD + requirements | Verification report |
| `/debug` | Minimal-context bug fixing with approval | Fix + notes |

## Core principles

1. **Reuse first.** Never recreate what exists. If a small change is needed, wrap the existing code.
2. **Ask, don't assume.**
3. **Don't overcomplicate.**
4. **Approval gates** before writing code, before each next phase, and before applying fixes.
5. **Docs follow code.** Run `/sync` after meaningful changes.

## Status values (feature README)

`requirements` → `phases-ready` → `implementing (phase N)` → `verified`

## LLM mapping for `/setup`

| LLM | Agent folder | Instructions file |
|---|---|---|
| Claude | `.claude/` | `CLAUDE.md` |
| GitHub Copilot | `.github/` | `.github/copilot-instructions.md` |
| Gemini | `.gemini/` | `GEMINI.md` |
| Other / generic | `.agent/` | `AGENTS.md` |