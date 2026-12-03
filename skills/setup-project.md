# Skill: setup-project

Goal: prepare a project for AI-assisted development using this kit.

1. Inspect: language/stack, build and test commands, existing docs (README, roadmap, decision logs), lint rules, hard constraints.
2. Summarize findings to the user in under 10 lines.
3. Grill the user (see `grill-me.md`) only on gaps: test command, domain terms, non-negotiable rules, where decisions are currently recorded.
4. Fill templates from `templates/`. Keep AGENTS.md under ~60 lines; move detail to linked docs.
5. Seed `CONTEXT.md` with 5-15 core domain terms from the codebase.
6. Seed ADRs from any decisions already documented (see `restructure-docs.md`).
7. Report what was created and what the user must still answer.
