---
name: plan-write-prd
description: Writes the PRD file from the confirmed grill answers and gets user approval. Sub-skill of plan. Read only when plan tells you to.
---

# Plan: Write PRD

**Input:** confirmed answers, feature name, open questions (from grill).
**Output:** `PRD/<feature-name>.md`.

## Steps

1. Create `PRD/` if it does not exist.
2. If `PRD/<feature-name>.md` exists, ask: overwrite, extend, or pick a new name.
3. Write the PRD using the template below. Use only what the user confirmed. Put anything unknown under Open questions. Never invent requirements or metrics.
4. Number functional requirements FR1, FR2... They are referenced by later specs and by `/verify-test`.
5. Set `Status: draft`, today's date, and the owner if known.
6. Show the PRD to the user. Apply edits. When the user approves, set `Status: approved`.
7. Add each significant decision to the Decisions log.

## Template

````
# PRD: <Feature Name>

- Status: draft | approved
- Date: <YYYY-MM-DD>
- Owner: <name>

## 1. Problem
What problem are we solving, and for whom?

## 2. Goals
-

## 3. Non-goals
-

## 4. Users and scenarios
| User | Scenario | Outcome |
|---|---|---|
| | | |

## 5. Features
- F1: <name> : <one-line description>
- F2: ...

## 6. Functional requirements
- FR1:
- FR2:

## 7. Non-functional requirements
Performance, security, accessibility, compatibility.

## 8. UX notes
Screens, flows, links to designs.

## 9. Dependencies and constraints
-

## 10. Success metrics
-

## 11. Open questions
-

## 12. Decisions log
| Decision | Why | Date |
|---|---|---|
| | | |
````

## Done when
The PRD file exists with `Status: approved` (or the user explicitly chose to leave it as draft).