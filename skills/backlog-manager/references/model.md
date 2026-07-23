# Backlog — Canonical Model & Architecture

## Why local-first

The backlog owns a **canonical model** stored as plain files. The skill's flow logic
talks only to this model — never to a specific tool. This is ports & adapters
(hexagonal): the model is the core; backends are interchangeable adapters.

```
        backlog skill (flow logic, tool-agnostic)
                     │  port: store / read items
   ┌─────────────┬───┴───────┬───────────────┐
 local md      GitHub       Notion          Jira
 (V1)          (V2, gh)     (V2, MCP)       (V2, MCP)
```

V1 ships only the local adapter. GitHub/Notion/Jira are deferred. An MCP is just one
transport toward a backend — the skill must never depend on one.

## Layout (in the target project)

```
.backlog/
├── config.yml          # flow (template + ordered states), backend, id counter
└── items/
    └── BL-0001.md      # one file per item
```

## Item schema (frontmatter = the contract)

| Field | Type | Rule |
| --- | --- | --- |
| `id` | string | `{prefix}-{n}`, zero-padded to 4 (e.g. `BL-0007`). Immutable. |
| `title` | string | Required, non-empty. |
| `state` | string | MUST be a member of `config.yml` `flow.states`. |
| `tags` | list | Optional. |
| `created` | datetime | ISO-8601 UTC. Immutable. |
| `updated` | datetime | ISO-8601 UTC. Bumped on every change. |

The markdown body holds description / notes. Keep it backend-agnostic — no
tool-specific fields — so migration is a pure export.

## Flow states

`flow.states` is the ordered active pipeline. `flow.terminal` lists the closed outcomes —
`done` (completed) and `dropped` (abandoned) — reachable from ANY state. Custom flows: set
`template: custom` and define your own ordered `states` + at least one `terminal`.

## Relationships

Optional id-pointer fields on an item, all backend-agnostic:

| Field | Shape | Meaning |
| --- | --- | --- |
| `parent` | one id | Hierarchy — this item is a subtask of the parent. |
| `depends_on` | list of ids | This item is blocked until every listed item reaches a terminal state (`done` or `dropped`). |
| `related` | list of ids | Soft, non-blocking link. |

Rules:
- Values must reference existing item ids. Listing flags dangling references.
- Roll-up is display-only in V1: a parent's state does not auto-change from its children.
- `depends_on` is surfaced in listings ("blocked by …") but does not lock a manual move — it informs.
- Migration: these pointers map to the backend's native subtasks/links (GitHub/Jira issue links, Notion relations) when an adapter is built.

## Migration path (V2)

Because the canonical model is complete and local, migrating to a third party is an
**adapter that pushes** the existing items:

1. Map canonical `state` → the target tool's column/status.
2. Map `id` → the tool's external id (store the mapping, e.g. in `config.yml`).
3. Iterate `.backlog/items/*.md`, create/update remote items, keep local as source of truth or hand off.

No flow logic changes — only a new adapter is added.
