---
name: plan-init-features
description: Creates the features/ folder with only the README script that explains how to build every feature folder, if it does not already exist. Sub-skill of plan. Read only when plan tells you to.
---

# Plan: Init Features

**Input:** none.
**Output:** `features/README.md` (only if missing). No feature folders.

## Steps

1. If `features/README.md` exists, do nothing. Tell the user it already exists. If it looks outdated compared to the script below, suggest `/sync` and move on.
2. Create `features/` and write `features/README.md` with exactly the content below.
3. Do not create any `features/<name>/` folder here.

## Content of features/README.md

````
# Features: How to Build a Feature Folder

This file is the script the agent follows whenever a new feature is started. Read it fully before creating anything.

## Folder layout

```
features/
├── README.md                  (this file)
└── <feature-name>/            kebab-case
    ├── README.md              how to read this feature's files
    ├── specs/
    │   ├── requirements.md
    │   ├── investigation.md
    │   └── implementation.md
    └── phases/
        ├── phase-01.md
        └── phase-02.md ...
```

A feature with several sub-features can group them: `features/<group>/<feature-name>/...`.

## Step 1: Specs (done by /feature-requirement)

Create exactly three files in `specs/`.

### requirements.md
- What the feature must do, taken from the PRD (link the PRD file).
- Functional requirements, each with an ID (FR1...) and acceptance criteria.
- Edge cases and error states.
- Out of scope.
- Answers to any questions asked of the user.

### investigation.md
- Current structure: relevant files, modules, tables, APIs (with paths).
- What can be reused as is.
- What needs a wrapper (and why the original stays untouched).
- What is truly new (and why nothing existing fits).
- Flows touched (see instructions/flow.md in the agent folder).
- Risks and unknowns.

### implementation.md
- Chosen approach and why (mention rejected alternatives briefly).
- Changes by area: frontend, backend, db, config.
- Files to create/modify with paths.
- API/data contracts.
- Test plan: what to test and how.

## Step 2: Phases (done by /phase-creation)

- Ask the user how to split: by layer (db, backend, frontend), by sub-feature, by risk, or custom.
- One file per phase: phase-01.md, phase-02.md, ...
- Each phase must be independently testable.
- Phase file format:

```
# Phase NN: <title>
- Status: todo | in-progress | done
- Depends on: <phase or none>

## Goal
## Scope (files / areas)
## Tasks
- [ ] ...
## Reuse notes
## Test steps
- [ ] ...
## Done when
## Log
```

## Step 3: Feature README

Write features/<feature-name>/README.md with:
- Feature summary (2-3 lines) and link to the PRD.
- Status line (requirements, phases-ready, implementing (phase N), verified).
- Reading order: README, requirements, investigation, implementation, current phase.
- One line per spec and phase file saying what it contains.
- Phase table with status.
- Last synced date/commit.

## Rules
- Never skip the investigation. Reuse comes first.
- Ask the user when anything is unclear. Do not assume.
- Keep files short and specific. No filler.
````

## Done when
`features/README.md` exists. No other feature files were created.