---
name: implementation-phase-implementation
description: Builds one phase from its phase file, with permission first, following the reuse and no-overcomplication rules. Sub-skill of implementation. Read only when implementation tells you to.
---

# Implementation: Phase Implementation

**Input:** the chosen phase file, plus the specs it points to.
**Output:** code changes for that one phase, tasks checked off, a Log entry.

## Steps

1. **Load context.** Read the phase file, then only the parts of `implementation.md` and `investigation.md` that this phase needs. Re-read `rules/reuse.md` and `rules/no-overcomplication.md`.

2. **Announce the plan and ask permission.** List the files you will read, create, modify, or wrap, and the tasks in order. Wait for approval before writing anything. Ask again before touching any file outside the phase scope.

3. **Start.** Set the phase `Status: in-progress`.

4. **Build task by task.**
   - Before writing anything new, search the codebase for an existing version. Follow the reuse notes.
   - If an existing piece almost fits, write a wrapper. Do not modify the original without the user's approval.
   - Keep changes minimal and follow the style in the instruction files.
   - Check off each task (`- [x]`) as it is finished.

5. **Stop and ask when:**
   - A requirement is unclear or the code contradicts the spec.
   - The change needs a new dependency, a new abstraction, or more files than planned.
   - You find something the investigation missed.

   Offer 2-3 options with a recommendation. Record the answer in the relevant spec or in the phase Log.

6. **Log.** Append to the phase `## Log`: date, what changed (files and one line each), reuse and wrapper decisions, and deviations from the plan with the reason.

7. **Do not test here.** Do only a quick sanity check (it builds or compiles). Real testing is `phase-verify`.

## Done when
All tasks are checked, the Log is written, and no unresolved question remains. Pass control to `phase-verify`.