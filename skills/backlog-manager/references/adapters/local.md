# Adapter — Local files (default)

The reference implementation. Store lives under `.backlog/` in the project root. This adapter
defines the canonical shape; the others map to it.

| Op | How |
| --- | --- |
| `preflight` | Always available (filesystem). |
| `init` | Create `.backlog/config.yml` (from `assets/config.template.yml`) with the chosen flow + `id.prefix`/`id.next`; create empty `.backlog/items/`. |
| `next_id` | `id.prefix` + `-` + `id.next` zero-padded to 4; then increment `id.next` in `config.yml`. |
| `create` | Write `.backlog/items/{id}.md` from `assets/item.template.md` with the canonical frontmatter. |
| `read` | Read `.backlog/items/{id}.md`. |
| `update` | Edit the item's frontmatter; bump `updated`; leave `id`/`created`. |
| `list` | Read all `.backlog/items/*.md`. |

Mapping: canonical == frontmatter (1:1).
