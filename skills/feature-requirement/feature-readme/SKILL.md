---
name: feature-requirement-feature-readme
description: Writes the feature's README that tells the agent how to read the spec and phase files, and sets the feature status. Sub-skill of feature-requirement. Read only when feature-requirement tells you to.
---

# Feature Requirement: Feature README

**Input:** feature path, PRD path, the three spec files.
**Output:** `<feature-path>/README.md`.

Write this last, so it describes files that actually exist.

## Steps

1. Read the three spec files and write a 2-3 line summary.
2. Fill the template below. Describe each file in one specific line (not "contains requirements"). Say what a reader will find there.
3. Set `Status: requirements`.
4. Set `Last synced` to the current short git commit and date (date only if no git).
5. The phases table starts with one row: `Not created yet. Run /phase-creation <feature-name>`.
6. Verify every path in the README exists.

## Template

````
# Feature: <Feature Name>

<2-3 line summary>

- PRD: `<relative path to PRD>`
- Status: requirements
- Last synced: <short-commit> (<YYYY-MM-DD>)

## Read in this order
1. `specs/requirements.md` : what must be built, with acceptance criteria.
2. `specs/investigation.md` : what exists today, what to reuse, wrap, or create.
3. `specs/implementation.md` : how it will be built.
4. `phases/phase-NN.md` : the current phase to work on.

## Files
| File | Contains |
|---|---|
| specs/requirements.md | |
| specs/investigation.md | |
| specs/implementation.md | |

## Phases
| Phase | Title | Status |
|---|---|---|
| | Not created yet. Run /phase-creation <feature-name> | |

## Notes
<!-- Decisions, caveats, links -->
````

## Done when
The README exists, all paths in it are valid, and `Status: requirements` is set.