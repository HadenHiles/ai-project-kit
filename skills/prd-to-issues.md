# Skill: prd-to-issues

Break a PRD into independently-grabbable issues using vertical slices (tracer bullets).

1. Each slice cuts through every layer (data, logic, UI) and is demoable/verifiable alone. No horizontal "do the whole DB" issues.
2. Prefer many thin slices. Mark each HITL (needs human decision) or AFK (agent can finish alone).
3. Present the slice list with dependencies (blocked-by) and ask the user to approve granularity.
4. Create issues in dependency order (`gh issue create`), each with: parent PRD link, what to build, acceptance criteria, blocked-by.
