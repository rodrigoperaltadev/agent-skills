# Adapter — Trello · REQUIRES a Trello MCP or REST credentials

Backend = a Trello board. Lists = states (columns), cards = items. The most natural fit for the
board model. Single source of truth = the board.

## Transport (pick what is available)

- **Trello MCP** (preferred if connected): confirm `mcp__*trello*` tools are present.
- **Trello REST API** otherwise: needs an API key + token. NEVER store these in `.backlog/config.yml`
  (it is committable) or in chat. Read them from env vars (`TRELLO_API_KEY`, `TRELLO_TOKEN`) or a
  secret store; config holds only `board_id`.

| Op | How |
| --- | --- |
| `preflight` | Trello MCP tools present, OR `TRELLO_API_KEY` + `TRELLO_TOKEN` set. If neither, HALT: connect the MCP or create a token (trello.com/app-key). Never ask the user to paste a token into chat or a file. |
| `init` | Record `backend: trello` + `board_id` in config. Map flow states → board Lists (create missing lists, in order). |
| `next_id` | None — Trello assigns the card id/shortLink = canonical id. |
| `create` | Create a card in the List matching `state`. |
| `read` | Get the card by id. |
| `update` | Move the card to the List matching the new state (a column move) + update fields. |
| `list` | Get the board's cards, grouped by List. |

Mapping: state→List; tags→Labels; title→card name; notes→card description; `parent`/children→checklists or linked cards; `related`/`depends_on`→card links; created/updated→card dates.

Security: treat key/token as secrets — env/secret store only, never in config or chat. If a token is ever exposed, revoke and rotate it.
