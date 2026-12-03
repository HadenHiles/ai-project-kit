# ai-project-kit

A plug-in kit that sets up any project for AI-assisted development, inspired by Matt Pocock's workflow:
grill-me alignment, PRDs, vertical-slice issues, ADRs, a shared domain glossary, and TDD.

## For agents: how to install this kit into a project

Follow these steps in the **target project** (not in this repo). Ask the user before overwriting any existing file; merge instead.

1. Locate this kit (clone `HadenHiles/ai-project-kit` somewhere, or use the path the user gives you). Call it `$KIT`.
2. Run the **Discovery** prompt: read `$KIT/skills/setup-project.md` and follow it. It inspects the project (stack, existing docs, roadmap, conventions) and interviews the user about gaps.
3. Copy and fill templates:
   - `$KIT/templates/AGENTS.md` -> `AGENTS.md` (root; the agent-neutral entry point)
   - `$KIT/templates/copilot-instructions.md` -> `.github/copilot-instructions.md` (short; points to AGENTS.md)
   - `$KIT/templates/CONTEXT.md` -> `CONTEXT.md` (domain glossary / ubiquitous language)
   - `$KIT/templates/adr/0000-template.md` -> `docs/adr/0000-template.md`, plus `docs/adr/README.md`
   - `$KIT/templates/ROADMAP.md` -> `ROADMAP.md` (slim: status + milestones only)
   - `$KIT/templates/github-prompts/*.prompt.md` -> `.github/prompts/` (Copilot slash-prompts)
   - `$KIT/skills/*.md` -> `docs/ai/skills/` (agent-neutral copies for Claude/Codex/etc.)
4. Fill every `{{PLACEHOLDER}}`. Do not invent facts; ask the user.
5. If the project already has a bloated roadmap/decision log, run `$KIT/skills/restructure-docs.md` to split it into ROADMAP (status), `docs/adr/` (decisions), and `CONTEXT.md` (terms).
6. Commit the result on a branch; do not touch CI workflows.

## The workflow the kit installs

| Step | Skill | Output |
|---|---|---|
| 1. Align | `grill-me` | Shared understanding; decisions and terms captured |
| 2. Define | `write-prd` | PRD (issue or `docs/prd/`) |
| 3. Slice | `prd-to-issues` | Vertical-slice issues (tracer bullets) |
| 4. Record | `write-adr` | `docs/adr/NNNN-title.md` for hard-to-reverse decisions |
| 5. Build | `tdd` | Red-green-refactor, one slice at a time |
| 6. Improve | `improve-architecture` | Deepening opportunities, refactor proposals |

## Principles

- Keep always-loaded files (AGENTS.md, copilot-instructions) tiny; link out to details.
- Decisions live in ADRs, vocabulary in CONTEXT.md, status in ROADMAP.md. Never mix.
- Agents ask questions one at a time, with a recommended answer, before building.
- Small, vertical, verifiable slices over horizontal layers.
