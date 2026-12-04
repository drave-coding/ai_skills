---
name: sync-detect-changes
description: Finds what changed in the repo since the last sync and lists which markdown files are stale. Sub-skill of sync. Read only when sync tells you to.
---

# Sync: Detect Changes

**Input:** none.
**Output:** a stale-docs report (kept in the conversation, not written to a file).

## Steps

1. **Find the baseline.** Read `Last synced:` in the agent instructions file. If missing, check feature READMEs. If there is no baseline, ask the user for a commit, a date, or "full scan".
2. **List changes.** With git: commits and changed files since the baseline (`git log <baseline>..HEAD --oneline`, `git diff --stat <baseline>..HEAD`). Without git: ask the user what changed, or do a full scan.
3. **Map changes to docs.** For each change, decide which doc it affects:

   | Change | Doc affected |
   |---|---|
   | New or moved shared util, component, service | `instructions/global.md` Reuse map, plus the domain file |
   | Schema or migration change | `instructions/db.md` Current entities |
   | New route, flow, or integration | `instructions/flow.md`, `backend.md` |
   | New dependency, framework or tooling change | Agent file project summary, domain instruction file |
   | Code for a feature changed or finished | That feature's README status, phase files, specs |
   | Renamed or deleted paths referenced in docs | Every doc that mentions the path |

4. **Check path validity.** Scan the md files for file paths and confirm they still exist. List broken ones.
5. **Check feature status.** For each feature, compare the README `Status:` and phase checklists with what the code shows (for example, a phase marked todo but its files exist).
6. **Produce the report:**
   - Baseline used
   - Summary of changes (grouped)
   - Stale docs table: Doc | Why stale | Suggested change
   - Broken paths
   - Items that need a user decision (code and spec disagree)

## Done when
The report is complete. Pass it to `update-docs`.