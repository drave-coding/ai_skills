---
name: feature-requirement-investigation
description: Inspects the current codebase and writes specs/investigation.md, deciding what to reuse, wrap, or create. Sub-skill of feature-requirement. Read only when feature-requirement tells you to.
---

# Feature Requirement: Investigation

**Input:** `specs/requirements.md`, agent instructions.
**Output:** `<feature-path>/specs/investigation.md`.

This is where the reuse rule is enforced. Read `rules/reuse.md` first.

## Steps

1. Read `instructions/global.md` (Reuse map), the relevant domain files, and `instructions/flow.md` if present.
2. For each requirement, search the codebase for existing code that does it or nearly does it: components, services, routes, helpers, tables, hooks, config. Record exact paths.
3. Classify every finding:
   - **Reuse as is:** does exactly what is needed.
   - **Needs a wrapper:** differs slightly. Plan an adapter that calls the original. The original stays unchanged.
   - **New:** nothing suitable exists. Write why.
4. Identify the flows touched (from `flow.md`) and how each is extended.
5. List risks and unknowns: shared code with many callers, missing tests, unclear ownership, data migration concerns.
6. Ask the user before reading or writing outside the feature's scope. If a case could go either way (modify the original or wrap it), ask and offer options with a recommendation.
7. If a requirement cannot be met without changing existing behavior, flag it and ask.

## Template

````
# Investigation: <Feature Name>

## Current structure (relevant parts)
| Area | Path | Notes |
|---|---|---|
| | | |

## Reuse as is
| Existing item | Path | Used for |
|---|---|---|
| | | |

## Needs a wrapper
| Existing item | Path | Why it differs | Wrapper plan |
|---|---|---|---|
| | | | |

## New (nothing suitable exists)
| Item | Why new |
|---|---|
| | |

## Flows touched
-

## Risks and unknowns
-
````

## Done when
Every requirement is mapped to reuse, wrapper, or new with paths, and the New list is justified.