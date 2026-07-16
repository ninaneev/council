# STATUS — Council

**v1 scaffold complete — 2026-07-15.**

All product files written and internally consistent: skill (`skills/council/SKILL.md`), facilitator agent (`agents/council-facilitator.md`), templates, worked example (Loomfield pricing-tier record + filled index), docs (INSTALL, HOW_TO_USE), README, LICENSE (MIT), BRIDGE. Repo is installable as-is via the steps in `docs/INSTALL.md`. Not yet initialized as a git repository; no public release yet.

## Next steps

1. Run the verification prompt from `docs/INSTALL.md` in a clean Claude Code session; tighten skill wording if any invariant (Contrarian-first, mandatory signal check, forced verdict, record written) fails to hold.
2. Record a demo video: one full council session on a real-feeling decision, ending on the written record. Keep it under 3 minutes; the verdict moment is the hook.
3. Add Council to the website listing / product catalog (positioning line: "Your AI agrees with everything you say. That's a bug.").
4. `git init`, first commit, publish to the public repo host.
5. Dogfood: run this repo's own future product decisions through the council and commit the records to `decisions/` — the repo should demonstrate its own practice.
6. v1.1 candidate: second example record with status `reversed`, showing the revisit loop admitting a wrong call (see BRIDGE.md open questions).

## Blockers

None.

---

## Session handoff 2026-07-15

- Done: repo scaffolded, committed (d2c5283), published public to https://github.com/ninaneev/council (MIT where applicable)

- Known broken: nothing known; no verification run in a clean session yet
- Next session: Clean-session verification run per docs/INSTALL.md verification prompt, then script the demo video.
