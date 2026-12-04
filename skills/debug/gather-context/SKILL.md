---
name: debug-gather-context
description: Collects the minimum context needed to understand a bug and reproduces it. Sub-skill of debug. Read only when debug tells you to.
---

# Debug: Gather Context

**Input:** the user's problem description.
**Output:** a short problem brief, kept in the conversation.

## Steps

1. **Clarify the symptom.** Ask only what is missing: expected vs actual behavior, exact error message or log, steps to reproduce, when it started, what changed recently. Ask in one batch.

2. **Read minimal docs, in this order, stopping when you have enough:**
   1. The agent instructions file (already read).
   2. The one domain instruction file that matches the area (`frontend.md`, `backend.md`, or `db.md`).
   3. `flow.md`, only the flow involved.
   4. If the bug relates to a feature: that feature's `README.md`, the relevant phase file, and only the spec section that covers the behavior.

3. **Ask permission** before reading code files or running anything.

4. **Reproduce.** Run the failing test or the reproduction steps. If you cannot reproduce it, say so and ask for more detail. Do not guess a fix for something you cannot reproduce.

5. **Narrow down.** Use stack traces, logs, and `git log` / `git diff` for recent changes in the affected files. Read only the files on the failing path.

6. **Write the brief:**
   - Symptom (expected vs actual)
   - How to reproduce
   - Area and files involved
   - Related feature and phase, if any
   - Recent changes that may be related
   - What has been ruled out

## Done when
The problem is reproduced (or the user confirmed it cannot be) and the brief is written. Pass it to `fix`.