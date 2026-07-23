# Adapter — Jira (via MCP) · REQUIRES MCP CONNECTED

Design guide. Implement when a Jira MCP server is connected in the session.

| Op | How |
| --- | --- |
| `preflight` | Confirm Jira MCP tools are present (search for `mcp__*jira*` tools). If absent, HALT: "Connect the Jira MCP server first." |
| `init` | Record `backend: jira`, `project_key`, and the board. Map flow states → Jira statuses that exist in the board's workflow. |
| `next_id` | None — Jira assigns the issue key (e.g. `PROJ-123`) = canonical id. |
| `create` | Create issue via the Jira MCP (project, summary=title, description=notes, labels). |
| `read` | Fetch issue by key via the MCP. |
| `update` | Transition status via the MCP — respect the board workflow (you cannot invent transitions). |
| `list` | JQL search via the MCP (by project + status). |

Mapping: state→Jira status (must match the workflow); tags→labels/components; `related`/`depends_on`→Jira issue links; created/updated→Jira fields.
