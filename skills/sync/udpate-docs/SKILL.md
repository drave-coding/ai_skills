---
name: sync-update-docs
description: Proposes and applies markdown updates from the stale-docs report, after user approval. Sub-skill of sync. Read only when sync tells you to.
---

# Sync: Update Docs

**Input:** the stale-docs report from `detect-changes`.
**Output:** updated md files and refreshed `Last synced` markers.

## Steps

1. **Propose.** Show the user a short list: for each doc, the exact edits you plan (added, changed, removed lines in plain words). Group by file.
2. **Resolve decisions.** For every item where code and spec disagree, ask the user which is correct. Offer 2-3 options with a recommendation. Do not assume.
3. **Wait for approval.** The user may approve all, approve some, or edit the plan.
4. **Apply.** Edit only the approved files. Rules:
   - Update facts (paths, tables, flows, statuses). Do not rewrite the user's decisions or reasoning.
   - Keep the existing structure and wording style of each file.
   - Do not delete a section without approval. Mark stale content `TODO: confirm` if unsure.
   - Keep files short.
5. **Refresh markers.** Set `Last synced: <short-commit> (<date>)` in the agent file and in every feature README you touched.
6. **Summarize.** List files changed with one line each, plus anything skipped and why.

## Done when
Approved edits are applied, markers are refreshed, and the summary is shown.