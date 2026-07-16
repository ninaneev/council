# Council — instructions for Claude

This repository is a shippable product: a decision-engine skill + agent for Claude Code. Users copy files from here into their own `.claude/` setup. Treat every file as user-facing.

## What lives where

- `skills/council/SKILL.md` — the council protocol. The single source of truth for advisor charters, mode rules, evidence grades, and record-writing steps.
- `agents/council-facilitator.md` — subagent that runs a full session end-to-end. Must stay behaviorally consistent with the skill.
- `templates/` — decision-record and index templates users copy into their projects.
- `examples/` — one fully worked decision record (Loomfield pricing-tier case) + filled index. This is the quality bar for what a session should produce.
- `decisions/` — decision records for *this repo's own* product decisions. Empty index at v1; use it (dogfood the council on Council's decisions).
- `docs/` — INSTALL.md and HOW_TO_USE.md.
- `BRIDGE.md` / `STATUS.md` — handoff context and current state. Update STATUS.md at the end of any session that changes the repo.

## Rules when editing

1. **The skill is canonical.** If you change an advisor charter, a mode rule, an evidence grade, or the record format, propagate the change to: `agents/council-facilitator.md`, `templates/decision-record.md`, `README.md`, `docs/HOW_TO_USE.md`, and the example if its structure is affected. Grep for the old wording before finishing.
2. **Protect the invariants.** Five fixed seats; Contrarian speaks first in full mode; signal check is mandatory before arguments; the council must reach a verdict (go / no-go / not-yet-with-tripwire only); records are append-only on revisit. Do not weaken these to make output friendlier — their unfriendliness is the product. Changing an invariant is a major product decision: run a full council on it and record it in `decisions/`.
3. **Frontmatter must stay valid.** `skills/council/SKILL.md` needs `name` + `description` (description starts with "Use when"). `agents/council-facilitator.md` needs `name`, `description`, `tools: Read, Write, Glob, Grep`. Breaking frontmatter silently breaks every user's install.
4. **Voice:** direct, concrete, senior, zero hype. No marketing superlatives, no emoji, no filler. Examples must argue like smart practitioners with real numbers — if a seat's argument could be pasted into any decision unchanged, it's not good enough.
5. **Consistency of the running example.** README, the example record, and its index all reference the Loomfield case (€49 Starter tier, 61% tickets / 9% revenue, revisit 2027-01-15). If you touch its numbers anywhere, fix them everywhere.
6. Never mention the tooling or process used to produce this repository. The product speaks for itself.

## Testing a change

There is no build. To verify behavior changes: copy the edited SKILL.md/agent into `~/.claude/` (or `.claude/` here), start a fresh session, and run the verification prompt in `docs/INSTALL.md`. Confirm: Contrarian first, evidence graded, a real verdict, record + index line written.
