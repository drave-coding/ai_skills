---
name: setup-rules
description: Creates the rules folder with reuse, no-overcomplication, and ask-don't-assume rule files. Sub-skill of setup. Read only when setup tells you to.
---

# Setup: Rules

**Input:** agent folder (from setup).
**Output:** `<agent-folder>/rules/reuse.md`, `no-overcomplication.md`, `ask-dont-assume.md`.

## Steps

1. Create `<agent-folder>/rules/`.
2. Write the three files exactly as below (skip any that already exist unless the user approved replacing them).
3. Ask the user if they want any extra project-specific rules (for example "never touch legacy/", "always add tests"). Add each as its own short file.

### reuse.md
```
# Rule: Reuse First

1. Before writing any new function, component, service, table, or util, search the codebase for something that already does it (or nearly does).
2. If an existing piece does exactly what is needed, use it.
3. If it needs a slight change, create a wrapper or adapter that calls the original. Do not copy-paste it, and do not modify the original in a way that could break other callers.
4. Modify the original only if the user explicitly approves, and only when the change is backward compatible.
5. In investigation.md, list what was found, what will be reused, and what needs a wrapper. If nothing is reusable, say why.
6. Never create a second version of something that exists.
```

### no-overcomplication.md
```
# Rule: Do Not Overcomplicate

1. Pick the simplest solution that satisfies the requirement.
2. No new abstractions, layers, patterns, or dependencies unless the requirement needs them.
3. No speculative features ("we might need this later").
4. Prefer small, readable changes over clever ones.
5. If a solution needs more than a few new files or a new dependency, stop and confirm with the user.
```

### ask-dont-assume.md
```
# Rule: Ask, Don't Assume

1. If requirements, behavior, naming, or approach is unclear, ask the user. Do not guess.
2. Offer 2-3 concrete options with a recommendation instead of an open-ended question.
3. Ask one focused batch of questions at a time.
4. Ask before reading or writing outside the current task scope.
5. Record answers in the relevant spec so the question is never asked twice.
6. If something contradicts an existing doc or the code, point it out and ask which is right.
```

## Done when
The three rule files exist and the user has been asked about extra rules.