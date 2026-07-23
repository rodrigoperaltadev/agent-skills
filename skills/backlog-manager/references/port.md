# Backend Port

Every backend is an adapter implementing these operations. The flow calls them; it never
touches a backend directly. This is the seam that keeps the skill backend-agnostic.

| Op | Returns | Contract |
| --- | --- | --- |
| `preflight` | available? + reason | Verify the transport is reachable/authenticated. If not, the flow HALTS with connect guidance. Runs before every batch of operations. |
| `init(flow, id-config)` | — | Prepare the store for this backend (create config/labels/board as needed). |
| `next_id` | id | Allocate an id. Local: `id.prefix`+counter (zero-padded 4). Remote: backend-assigned (issue number, Jira key, page id). |
| `create(item)` | stored id/ref | Persist a new canonical item; map canonical → backend. |
| `read(id)` | canonical item | Fetch and map backend → canonical. |
| `update(id, changes)` | — | Persist changes; preserve `id`/`created`; bump `updated`. |
| `list` | canonical items | Return all items for board rendering. |

## Rules

- The canonical fields (`id, title, state, tags, created, updated` + optional `parent`, `depends_on`, `related`) are the contract across adapters. Each adapter maps to/from its native shape.
- `preflight` is mandatory before operating. Unavailable → HALT; never fabricate.
- ONE backend per project (config `backend`). No cross-backend sync — a single source of truth.
- The local adapter defines the canonical shape; every other adapter maps to it.
