# Adapter — Notion (via MCP) · REQUIRES MCP CONNECTED

Design guide. Implement when a Notion MCP server is connected in the session.

| Op | How |
| --- | --- |
| `preflight` | Confirm Notion MCP tools are present (search for `mcp__*notion*` tools). If absent, HALT: "Connect the Notion MCP server first." |
| `init` | Record `backend: notion` + `database_id`. Map flow states → a Status/Select property on the database. |
| `next_id` | None — the Notion page id = canonical id. |
| `create` | Create a page in the database via the MCP (Title=title, Status=state, Tags=multi-select). |
| `read` | Retrieve the page by id via the MCP. |
| `update` | Update the Status property via the MCP. |
| `list` | Query the database via the MCP. |

Mapping: state→Status property; tags→Multi-select; `related`/`depends_on`→Relation property; created/updated→Notion created/edited time.
