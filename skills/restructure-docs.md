# Skill: restructure-docs

Use when a project has a bloated roadmap/decision log.

1. Read the whole document. Classify every section as: STATUS (what's done/next), DECISION (why we chose X), TERM (domain vocabulary), SPEC (feature detail), HISTORY (past log), RULE (agent instructions).
2. Propose a mapping table to the user before moving anything:
   - STATUS -> `ROADMAP.md` (target under ~100 lines: current status, milestones as checklists, links)
   - DECISION -> one ADR each in `docs/adr/` (status: accepted, dated from history if known)
   - TERM -> `CONTEXT.md`
   - SPEC -> `docs/specs/<area>.md`, linked from ROADMAP
   - HISTORY -> `docs/history/` (or leave in existing history file)
   - RULE -> `AGENTS.md` (short)
3. After approval, move content verbatim where possible; do not silently change locked decisions.
4. Leave pointers (links) where content moved. Verify no section was dropped.
