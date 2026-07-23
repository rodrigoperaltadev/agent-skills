# Adapter — GitHub (via `gh`)

Backend = GitHub Issues in a repo. Single source of truth = the repo's issues. No local mirror.

| Op | How |
| --- | --- |
| `preflight` | `gh auth status` (authenticated?) and confirm the target repo (`gh repo view <owner/name>`). If either fails, HALT: run `gh auth login` / set `repo` in config. |
| `init` | Record `backend: github` + `repo: owner/name` in config. Represent each flow state as an issue label `state:<name>` (`gh label create`), or a Projects board column if the user prefers. |
| `next_id` | None — GitHub assigns the issue number on create. Canonical `id` = `#<number>` (or `owner/name#<number>`). |
| `create` | `gh issue create --title <title> --body <notes> --label state:<state>[,<tags>]`. Capture the returned number as the id. |
| `read` | `gh issue view <n> --json number,title,state,labels,body,createdAt,updatedAt`. |
| `update` | Move state = swap the `state:*` label (`gh issue edit <n> --add-label / --remove-label`). Optionally close on the terminal state. |
| `list` | `gh issue list --json number,title,labels,state,createdAt,updatedAt` (read state from the `state:*` labels). |

Mapping: title→title; state→`state:*` label; tags→labels; created/updated→GitHub timestamps;
`related`/`depends_on`→issue references / task lists in the body; terminal state→closed (optional).

Rule: labels are the single source of state. Never also keep a local copy.
