---
name: review-calls
description: Review recent AI calls and diagnose a bad call using transcript, grading, and tool calls.
---

# Review calls

1. If the user belongs to more than one organization, `list_orgs` → `set_organization` first. Single-organization users are selected automatically.
2. Use `list_calls` with `excludeGhost: true` and optional date/outcome filters.
3. For a bad call, `get_call` with that `callId` — read transcript, grading, and `toolCalls`.
4. Summarize root cause (routing, tool failure, ghost, script) without inventing payment data.
