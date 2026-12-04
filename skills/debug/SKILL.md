---
name: debug
description: Debugs a bug or failing behavior with minimal context, finds the root cause, and fixes it only after user approval. Use when the user runs /debug, reports an error or broken behavior, or when a phase test or verification fails.
---

# Debug (router)

Invoked as `/debug <short description of the problem>` (or from a failing phase test).

## Steps

1. **Preflight.** Read the agent instructions file and `rules/`. Keep context small. Do not read every spec.
2. **Gather context.** Read `./gather-context/SKILL.md` and follow it. It returns a short problem brief.
3. **Fix.** Read `./fix/SKILL.md` and follow it. It finds the root cause, proposes a fix, waits for approval, applies it, and retests.
4. **Hand off.**
   - If the fix changed shared code, tables, flows, or behavior described in docs, suggest `/sync`.
   - If the bug came from a feature phase, tell the user they can resume `/implementation <feature-name>`.
   - If the fix needs a spec change, suggest `/feature-requirement <feature-name>`.

## Do not
- Do not apply any fix without the user's approval.
- Do not load more context than the problem needs.