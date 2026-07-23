# Backlog Quality Gates

Prevent a tidy backlog of bad items — a consistent system can still hold garbage. These are
lightweight FALLBACKS, not a rigid always-on schema: evaluate silently; interrupt the user only
when information is missing or an item is oversized.

## 1. Clarity gate

An item may have an EMPTY body only if the title is independently actionable and unambiguous.
- Clear by title alone → "Fix typo in onboarding title".
- NOT clear → "Define privacy baseline", "Improve appointment flow", "Design payment tracking".

When the title isn't enough, the body must include:
```
Purpose:         <why / expected outcome>
Scope:           <what's in>
Out of scope:    <what's out>
Acceptance notes:<the signal that it's done>
```
Rule: never invent acceptance criteria, scope, or business rules — ASK.

## 2. Scope-sizing gate

Before creating, classify:
- **task** — one coherent work unit, actionable in a session
- **epic** — broad outcome needing child items
- **spike** — research / unknowns
- **chore** — operational / support work

Epic signals (any one → probably an epic): multiple domains · several independent decisions ·
natural internal dependencies · no clear acceptance · not doable in one session.

## 3. Decomposition gate

If an item contains more than one independent outcome → create a parent epic + child items, not one
oversized item. Suspicious heuristics:
- "and" in the title
- acceptance notes with 3+ distinct results
- mixes legal + product + technical → almost certainly an epic
- mixes design + implementation + external validation → split
- blocks other work → likely an epic or a spike

## 4. Epic convention (reuses `tags` + `parent` — no new fields)

- An epic is a normal item tagged `epic`.
- Children reference the epic via `parent`.
- An epic may stay in `backlog` while children move through the flow.
- Never mark an epic `done` until all non-dropped children are terminal.

## Analyze (hygiene) checklist

Read all items (`list`) and report:
- oversized items (fail the scope-sizing gate)
- unclear items (empty body + non-self-actionable title)
- missing relationships (obvious dependencies not linked)
- dangling dependencies (point to a missing id)
- epics without children
- children whose `parent` is not tagged `epic`
