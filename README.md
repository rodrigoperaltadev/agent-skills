# agent-skills

Opinionated, LLM-first agent skills by [@rodrigoperaltadev](https://github.com/rodrigoperaltadev).
Install with the [`skills`](https://skills.sh) CLI.

## Skills

### `backlog-manager`

Manage a project backlog from your agent — over a **pluggable backend** (local files, GitHub,
Trello, Jira, Notion) — with **quality gates** that stop a tidy backlog of bad items.

```bash
npx skills add rodrigoperaltadev/agent-skills@backlog-manager
```

**What it does**
- One canonical model, pluggable backends (ports & adapters). **One backend per project = single source of truth.**
- Configurable **flow templates** (`basic` / `dev` / `personal` / custom) with terminal states (`done`, `dropped`).
- **Task relations**: `parent` (hierarchy / epics), `depends_on` (blocking), `related`.
- **Quality gates**: clarity, scope-sizing, decomposition, epic convention — plus an **`analyze`** hygiene mode that flags oversized/unclear items, dangling relationships, and untagged epics.
- Backend-agnostic canonical items — migration-ready.

**Quick start** — ask your agent:
> "set up a backlog" · "add X to the backlog" · "move BL-0007 to in-progress" · "analyze my backlog"

It detects `.backlog/`, offers a flow template, and manages items as markdown (local) or via the configured backend.

**Backends**
| Backend | Transport | Status |
| --- | --- | --- |
| local (default) | `.backlog/` files | zero setup |
| github | `gh` CLI | ready |
| trello / jira / notion | MCP or API | see the adapter references |

## License

[Apache-2.0](LICENSE).
