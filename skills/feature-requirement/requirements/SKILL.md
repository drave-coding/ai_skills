---
name: feature-requirement-requirements
description: Writes specs/requirements.md from the PRD with IDs and acceptance criteria. Sub-skill of feature-requirement. Read only when feature-requirement tells you to.
---

# Feature Requirement: Requirements

**Input:** PRD path, feature path.
**Output:** `<feature-path>/specs/requirements.md`.

## Steps

1. Read the PRD fully.
2. Turn each PRD functional requirement into a row with the same ID (FR1, FR2...). Add measurable acceptance criteria for each. If you must split or add a requirement, use a new ID (FR1a) and note why.
3. List edge cases and error states. Include the ones from the PRD and any you can see are missing.
4. Copy out-of-scope items from the PRD non-goals and add anything the user excludes.
5. Ask the user about every vague criterion or missing edge case in one batch. Record each answer in the Clarifications table.
6. If an answer changes the PRD, tell the user and ask whether to update the PRD too.

## Template

````
# Requirements: <Feature Name>

PRD: `<relative path to PRD>`

## Summary

## Functional requirements
| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR1 | | |

## Edge cases and error states
-

## Out of scope
-

## Clarifications (Q&A with user)
| Question | Answer |
|---|---|
| | |
````

## Done when
Every PRD requirement appears with testable acceptance criteria, and no open question remains unrecorded.