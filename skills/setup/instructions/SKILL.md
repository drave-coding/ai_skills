---
name: setup-instructions
description: Creates the instructions folder with global, frontend, backend, db, and flow markdown files, filled from the real codebase. Sub-skill of setup. Read only when setup tells you to.
---

# Setup: Instructions

**Input:** agent folder, project type, list of instruction files to create (from setup).
**Output:** `<agent-folder>/instructions/<file>.md` for each chosen file.

## Steps

1. Create `<agent-folder>/instructions/`.
2. For each chosen file, inspect the codebase first, then write the file using the outline below. Fill with real values (names, paths, commands). If something cannot be determined, write `TODO: ask user` and add it to a question list.
3. Ask the user the question list in one batch. Update the files with the answers.
4. Keep every file short and specific. Facts only, no filler.

## Emphasis for every file
Reuse comes first. Each file must state: search for existing code before writing new code; if an existing piece almost fits, write a wrapper and keep the original unchanged.

## Outlines

### global.md
- Purpose (one line)
- Project structure: short tree of top-level folders and what each is for
- Naming conventions: files, functions/variables, components/classes
- Code style: formatter/linter and config path, import rules
- Error handling and logging
- Testing: runner, location of tests, run command
- **Reuse map** (table: Thing | Path | Use it for). Seed it with the obvious shared utilities, components, services, and hooks you find.
- Git: branch and commit conventions

### frontend.md (if chosen)
- Stack: framework, styling, state, routing
- Structure: where pages, components, hooks, services, assets live
- Component rules: check existing components first, wrap don't duplicate, keep small
- Data fetching: where the API client lives and how calls are made
- Forms and validation pattern
- Accessibility and UX baseline

### backend.md (if chosen)
- Stack and runtime version
- Structure: routes/controllers, services, models, middleware, config
- Layering: controller parses and responds, service holds logic, data access holds queries
- API conventions: URL style, response shape, auth, validation
- Reuse: check existing services/middleware/helpers first, wrap don't fork
- Config and secrets handling

### db.md (if chosen)
- Engine and version
- Schema and migration locations
- Rules: all changes via migrations, reversible where possible, extend existing tables before creating new ones, naming, indexes need justification
- **Current entities** (table: Entity | Purpose | Key relations), seeded from the schema
- Migration commands

### flow.md (if chosen)
- Main flows, one section each (login, core user journeys, data sync). Each lists: trigger, frontend path, backend path, tables touched, resulting UI update.
- Cross-cutting flows: auth/session, error propagation, background jobs
- Rule: every new feature's `investigation.md` must state which flows it touches.

## Done when
All chosen files exist, contain real project details, and the user has answered the TODO questions (or explicitly deferred them).