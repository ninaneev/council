# Installing Council

Council installs into Claude Code as one skill and one agent, plus a `decisions/` directory in each project where you want records kept. No dependencies, no build step — it's Markdown that Claude Code loads natively.

## Where things go

| Piece | Personal (all projects) | Per-project |
|---|---|---|
| Skill | `~/.claude/skills/council/SKILL.md` | `<project>/.claude/skills/council/SKILL.md` |
| Agent | `~/.claude/agents/council-facilitator.md` | `<project>/.claude/agents/council-facilitator.md` |
| Records | — | `<project>/decisions/` |

Personal install makes the council available everywhere; per-project install keeps it (and its records) scoped to one repo. Records are always per-project — they belong next to the code and strategy they govern.

## Steps (personal install)

macOS / Linux / Git Bash:

```bash
# from the root of this repository
mkdir -p ~/.claude/skills/council ~/.claude/agents
cp skills/council/SKILL.md ~/.claude/skills/council/SKILL.md
cp agents/council-facilitator.md ~/.claude/agents/council-facilitator.md
```

Windows PowerShell:

```powershell
# from the root of this repository
New-Item -ItemType Directory -Force "$HOME\.claude\skills\council", "$HOME\.claude\agents" | Out-Null
Copy-Item skills\council\SKILL.md "$HOME\.claude\skills\council\SKILL.md"
Copy-Item agents\council-facilitator.md "$HOME\.claude\agents\council-facilitator.md"
```

For a per-project install, use `<project>/.claude/` instead of `~/.claude/` in the paths above.

## Set up the records directory (per project)

In each project where you'll run full councils:

```bash
mkdir -p decisions
cp templates/DECISIONS.md decisions/DECISIONS.md
```

Optionally copy `templates/decision-record.md` into the project too (e.g. under `templates/`) so the facilitator finds it locally; if it's absent, the facilitator falls back to its built-in record structure.

## Verify

Start a new Claude Code session (skills and agents are loaded at session start) in a project with a `decisions/` directory, and paste:

```
Convene a full council: should we switch our onboarding from self-serve to mandatory sales calls?
Context: 40 signups/month, 8% activate, we have one founder doing everything.
```

You should see, in order:

1. The decision framed as one question with options, including "do nothing."
2. A signal check that grades the evidence (with this thin context, mostly C — that's correct behavior).
3. Five advisor arguments, **Contrarian first**.
4. A verdict — go, no-go, or not-yet-with-tripwire. If you get "it depends" with no tripwire, the skill isn't loaded; check the file paths above and restart the session.
5. A new file in `decisions/` and a new line in `decisions/DECISIONS.md`.

Quick-mode check: ask for any significant recommendation ("should I price this at €200 or €500?") and confirm the five one-liner council block appears at the end.

## Uninstall

Delete the two copied files. Your `decisions/` directories are yours — keep them; they're the asset.
