---
name: sync
description: Brings the markdown context (AGENTS file, instructions, feature folders) up to date with the current code after new commits or changes. Use when the user runs /sync, or when docs look outdated compared to the code. Never edits source code.
---

# Sync (router)

Docs lag behind code. This skill finds what is stale and fixes the docs only.

## Steps

1. **Preflight.** Confirm the agent instructions file exists. If not, suggest `/setup` and stop.
2. **Detect.** Read `./detect-changes/SKILL.md` and follow it. It returns a stale-docs report.
3. **Update.** Read `./update-docs/SKILL.md` and follow it. It proposes edits, waits for approval, then applies them.
4. **Hand off.** Summarize what changed. If a feature's code and spec disagree in a way that needs a decision, suggest `/feature-requirement` or `/debug` as appropriate.

## Do not
- Do not edit source code, tests, or config. Docs only.
- Do not write any doc before the user approves the proposal.