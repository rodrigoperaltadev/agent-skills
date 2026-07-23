---
name: backlog-manager
description: "Trigger: backlog, board, add to backlog, capture idea, triage, move card, set up backlog. Manage a project backlog over a pluggable backend (local, GitHub, Trello, Jira, Notion)."
license: Apache-2.0
metadata:
  author: rodrigo-peralta
  version: "2.3"
---

## Activation Contract

Load when the user works with a project backlog: capturing an idea, adding, listing, or triaging items, moving an item between states, or setting up a backlog. Project-level. The flow talks to a canonical model through a backend PORT; the configured backend (local files by default) is one adapter behind that port.

## Hard Rules

- ONE backend per project (config `backend`) = the single source of truth. Never keep a parallel local mirror when a remote backend is configured, and never sync two sources.
- The project's backlog config always lives at `.backlog/config.yml` (records `backend` + any backend-specific keys). Only the local adapter also stores items under `.backlog/items/`; remote backends keep items in the tool.
- The flow talks to the PORT, never to a backend directly. All storage goes through the configured adapter (`references/adapters/`).
- Before any operation, run the adapter's `preflight`. If its transport is unavailable (`gh` not authenticated, MCP tools absent, …), HALT and tell the user how to connect it. NEVER fabricate results.
- `state` MUST be one of `flow.states` in the config. Never invent or hardcode states.
- Terminal states (`flow.terminal`, e.g. `done`, `dropped`) are closed outcomes reachable from ANY state; moving to one is always valid. `dropped` = abandoned, distinct from `done` = completed — never fake a drop as `done`, and never delete the item.
- Canonical item contract (backend-agnostic): `id, title, state, tags, created, updated`. The `id` is allocated by the adapter's `next_id` (local: `id.prefix`+counter, zero-padded to 4 e.g. `BL-0007`; remote backends assign their own — issue number/key/page id).
- Get real timestamps with `date -u +"%Y-%m-%dT%H:%M:%SZ"`; never guess. Preserve `id`/`created`; bump `updated`.
- Relationships are OPTIONAL id pointers: `parent`, `depends_on`, `related` — must reference existing ids; keep backend-agnostic.
- Keep the model migration-ready: never add backend-specific fields to the canonical item.
- Quality gates (detail in `references/quality-gates.md`): a body may be EMPTY only if the title is self-actionable; else require Purpose / Scope / Out-of-scope / Acceptance. Never invent acceptance, scope, or business rules — ASK.
- Right-size before creating: one coherent work unit. >1 independent outcome → a parent `epic` (item tagged `epic`) + `parent`-linked children, not one oversized item. Never mark an epic `done` until non-dropped children are terminal.

## The port

Every adapter implements these (contract in `references/port.md`):
`preflight` · `init(flow)` · `next_id` · `create(item)` · `read(id)` · `update(id, changes)` · `list`.

## Decision Gates

| Situation | Action |
| --- | --- |
| No backlog configured | Setup gate: choose backend (default local) + flow template (basic/dev/personal/custom); `init` via the adapter. Only if the user chooses. |
| Backlog configured | Read config; resolve `backend`; run adapter `preflight`; operate via the port. |
| Adapter preflight fails | HALT with connect steps (`gh auth login`, connect the Jira/Notion MCP, …). Do NOT fabricate. |
| User wants a state outside the flow | Refuse; offer to edit `flow.states`, or switch to `template: custom`. |
| User wants a custom flow | Set `template: custom`; define an ordered `flow.states` + at least one `flow.terminal`; validate non-empty and unique. |
| User abandons / won't-do an item | Move it to the `dropped` terminal state (not `done`, not delete). |
| Listing a hierarchy | Indent children under their `parent`; each keeps its own state. |
| Item `depends_on` a non-terminal dependency | Annotate as blocked ("blocked by …"); never hide it. If a dependency is `dropped`, flag "depends on dropped BL-XXXX — review". |
| Relationship points to a missing id | Flag the dangling reference; do not invent or crash. |
| Title not self-explanatory | Require a body (Purpose/Scope/Out-of-scope/Acceptance) or ASK. |
| Item has >1 independent outcome | Propose a parent `epic` + children, not one oversized item. |

## Execution Steps

1. Read `.backlog/config.yml` to resolve the `backend`. If it doesn't exist, run the setup gate.
2. `preflight` the adapter. If unavailable, HALT with connect instructions.
3. Setup (first time): pick backend + flow template (render templates as flow chains); `init` via the adapter.
4. Add: normalize the request → evaluate CLARITY (title self-actionable? else require a body or ASK) → evaluate SCOPE (task/epic/spike/chore; >1 outcome → propose an epic + children) → only when clear & right-sized: `next_id` (adapter), build the canonical item (`title`, `state`=`flow.states[0]`, timestamps, tags, optional relationships), `create`. Ask ONLY when info is missing or the item is oversized — not for everything. See `references/quality-gates.md`.
5. Move: `read` the item, validate the target ∈ `flow.states`, `update` state + bump `updated`.
6. List / triage: `list` via the adapter; group by flow order (include empty states); indent children under parent; annotate blocked-by.
7. Analyze (hygiene): `list`, then report oversized items, unclear items, missing/dangling relationships, epics without children, and children whose `parent` isn't tagged `epic`. See `references/quality-gates.md`.
8. Report what changed.

## Output Contract

Return: action taken, affected ids + new states, the active backend + flow template, and where changes landed (file paths for local; issue URLs/keys for remote). Listings grouped by state in flow order (empty states with counts), children indented, blocked items marked. On creation, also return: any parent/child (epic) structure created, items intentionally left with a placeholder (empty) body, and items that need clarification. Analyze returns the hygiene report.

## References

- `references/port.md` — the backend port contract every adapter implements.
- `references/model.md` — canonical model, item schema, relationships, migration.
- `references/quality-gates.md` — clarity / scope-sizing / decomposition gates, epic convention, analyze checklist.
- `references/adapters/local.md` — local files adapter (default).
- `references/adapters/github.md` — GitHub adapter via `gh`.
- `references/adapters/trello.md` — Trello adapter (MCP or REST + credentials).
- `references/adapters/jira.md`, `references/adapters/notion.md` — MCP-backed adapters (require the MCP connected).
- `assets/flow-templates.yml`, `assets/config.template.yml`, `assets/item.template.md`.
