---
name: setup
description: One-time bootstrap of the agent workflow in a project. Use when the user runs /setup <llm> or when the project has no agent folder or agent instructions file. Creates the agent folder, global instructions, rules, and the AGENTS-style file for the chosen LLM.
---

# Setup (router)

Invoked as `/setup <llm>`. Example: `/setup claude`.

## Steps

1. **Pick the LLM.** Use the argument. If missing, ask: Claude, GitHub Copilot, Gemini, or other.

   | LLM | Agent folder | Instructions file |
   |---|---|---|
   | Claude | `.claude/` | `CLAUDE.md` (project root) |
   | GitHub Copilot | `.github/` | `.github/copilot-instructions.md` |
   | Gemini | `.gemini/` | `GEMINI.md` (project root) |
   | Other / generic | `.agent/` | `AGENTS.md` (project root) |

2. **Detect the project type.** Look at manifests and folders (package.json, requirements.txt, pom.xml, go.mod, src/, client/, server/, prisma/, migrations/, etc.). Classify and choose the instruction files:

   | Type | Instruction files |
   |---|---|
   | Fullstack | global, frontend, backend, db, flow |
   | Backend only | global, backend, db, flow |
   | Frontend only | global, frontend, flow |
   | Library / script / other | global |

   Show the user the detected type, stack, and file list. Ask for confirmation or corrections.

3. **Check for existing setup.** If the agent folder or instructions file already exists, do not overwrite. Ask the user whether to skip, merge, or replace each file. If this is an update of an existing setup, suggest `/sync` instead.

4. **Run the sub-skills in this order.** Read each one only when you reach it:
   1. `./instructions/SKILL.md`
   2. `./rules/SKILL.md`
   3. `./agent-file/SKILL.md`

   Carry these values between them: LLM, agent folder, instructions file path, project type, list of instruction files created.

5. **Report.** Print the tree of what was created.

6. **Hand off.** Tell the user:
   - Copy the skills folder into `<agent-folder>/skills/` if not already there.
   - Next step is `/plan` to define the first feature.
   - `features/` and `PRD/` are created by `/plan`, not here.

## Do not
- Do not create `features/` or `PRD/` here.
- Do not invent stack details. Unknowns are marked `TODO` and asked about.