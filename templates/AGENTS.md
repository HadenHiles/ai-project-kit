# {{PROJECT_NAME}} - Agent Instructions

{{ONE_LINE_DESCRIPTION}}

## Read first
- `ROADMAP.md` for current status and next task.
- `CONTEXT.md` for domain terms; use them exactly.
- `docs/adr/` for decisions already made. Do not contradict an accepted ADR; supersede it with a new one and ask the user first.

## Commands
- Test (targeted): {{TEST_COMMAND}}
- Lint/analyze: {{LINT_COMMAND}}
- Run: {{RUN_COMMAND}}

## Rules
{{NON_NEGOTIABLE_RULES}}
- Be frugal: run only targeted tests for the code you changed; state what they cover.
- Do not create or modify CI workflows unless asked.

## Workflow
Skills live in `docs/ai/skills/`: grill-me, write-prd, prd-to-issues, write-adr, tdd, improve-architecture.
Before building anything non-trivial, grill the user first. Work in vertical slices.
At session end, update ROADMAP.md status.
