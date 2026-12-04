---
name: feature-requirement-implementation-spec
description: Writes specs/implementation.md describing how the feature will be built, using the investigation results. Sub-skill of feature-requirement. Read only when feature-requirement tells you to.
---

# Feature Requirement: Implementation Spec

**Input:** `specs/requirements.md`, `specs/investigation.md`.
**Output:** `<feature-path>/specs/implementation.md`.

## Steps

1. Read both specs and `rules/no-overcomplication.md`.
2. Propose the approach. If more than one reasonable approach exists, present 2-3 options with trade-offs and a recommendation, and ask the user to pick. Record the choice and one line on each rejected option.
3. Break the changes down by area: database, backend, frontend, config/infra. Use the reuse and wrapper decisions from the investigation. Do not introduce new things the investigation did not justify.
4. List every file to create, modify, or wrap, with its path and purpose.
5. Define contracts: endpoints, request and response shapes, data models, events.
6. Write the test plan: what to test, how, and the expected result. Cover each acceptance criterion from `requirements.md`.
7. Check the plan against the rules: anything over-engineered, any new dependency, any copy of existing code. Fix or ask the user.
8. Show a short summary to the user and apply edits.

## Template

````
# Implementation: <Feature Name>

## Approach
<chosen approach and why; rejected alternatives in one line each>

## Changes by area
### Database
-
### Backend
-
### Frontend
-
### Config / infra
-

## Files
| Action | Path | Purpose |
|---|---|---|
| create / modify / wrap | | |

## Contracts
<!-- API endpoints, request/response shapes, data models -->

## Test plan
| What | How | Expected |
|---|---|---|
| | | |
````

## Done when
Every requirement is covered by a change and a test, every file has a path, and the user approved the approach.