<!-- magpie:begin · written by magpie from its Library -->
---
description: Global agent instructions shared by Codex
alwaysApply: true
---

## Poteto Mode
- Using potato-mode for tasks

## Slack

- For any Slack task, use the `agent-slack` CLI.
- Prefer `agent-slack` over browser or UI automation for Slack reads, searches, and writes unless the user explicitly requests another method.


## Knowledge Base

- Use the Craft MCP as the canonical knowledge base.
- Search and read relevant documents through the Craft connector when a task depends on prior decisions, project context, or personal knowledge.

## Code and Documentation

- When repository documentation and existing code disagree, follow the conventions used in the existing code.
- When you change code, update the documentation that describes it in the same commit so that it matches reality.
- In the final response, list every inconsistency you found between the documentation and the code.

## Code Structure

- Keep logic in one function unless extracting it makes the code composable or reusable.
- Validate unknown values once at the boundary that owns them. Pass typed values inward instead of repeating `typeof value === "object"` and property-existence checks. Do not defensively revalidate values already guaranteed by a schema, constructor, or internal type.
- Do not extract single-use helpers preemptively. Inline the logic at the call site unless the helper is reused, hides a genuinely complex boundary, or has a clear independent name that improves the caller.
- Before adding complexity for a speculative or vanishingly unlikely race or security edge case, explain the concrete failure mode, likelihood, and complexity cost to the user and get their buy-in. Do not silently expand scope for theoretical robustness.
- Avoid `try` and `catch` where possible.

@/Users/knchst/.codex/RTK.md
<!-- magpie:end -->
