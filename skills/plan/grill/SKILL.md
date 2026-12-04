---
name: plan-grill
description: Interviews the user about a feature until the PRD can be written without guessing. Sub-skill of plan. Read only when plan tells you to.
---

# Plan: Grill

**Input:** the user's feature idea.
**Output:** a confirmed summary of answers, kept in the conversation.

## Steps

1. **Light context check.** Look in `PRD/` for existing PRDs that overlap with this idea. If one overlaps, tell the user and ask: extend it, replace it, or keep separate. Do a quick scan of the codebase only to ask better questions. Deep investigation comes later in `/feature-requirement`.
2. **Interview in rounds.** One topic group per round, 2-5 questions per round. Offer concrete options with a recommendation where possible (see `rules/ask-dont-assume.md`). Cover these groups in order, skipping what the user already answered:
   1. **Problem:** what problem, for whom, why now.
   2. **Users and scenarios:** who uses it, main scenarios, expected outcome.
   3. **Scope:** goals, non-goals, sub-features (F1, F2...).
   4. **Behavior:** functional requirements, edge cases, error states.
   5. **Non-functional:** performance, security, accessibility, compatibility.
   6. **UX:** screens, flows, designs or references.
   7. **Constraints:** dependencies, deadlines, tech limits, things that must not change.
   8. **Success:** how we know it worked.
3. **Challenge.** Push back on vague answers ("fast", "simple", "like X"). Ask for a measurable or concrete version. Point out conflicts between answers and ask which one wins.
4. **Read back.** Summarize everything in a short structured list. Ask: "Anything wrong or missing?" Fix and repeat until the user confirms.
5. **Park unknowns.** Anything the user cannot answer yet goes on an "open questions" list. Do not invent answers.
6. **Pick a name.** Propose a kebab-case feature name and get the user's approval. It is used for the PRD file and the feature folder.

## Done when
The user confirmed the summary and the feature name. Pass both, plus the open questions, to `write-prd`.