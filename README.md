# Council

**Your AI agrees with everything you say. That's a bug.**

Council is a decision engine for Claude Code. Before any major decision — pricing, architecture, go/no-go, hiring, strategy — it convenes five adversarial advisors, forces the strongest case against your position, and writes a permanent decision record you can revisit when reality reports back.

## The problem

Large language models are trained to be helpful, and "helpful" bleeds into "agreeable." Ask an AI whether your pricing is right and it will find reasons it is. Ask whether you should build the feature and it will draft the spec. For a founder or operator deciding alone, this is worse than useless: it manufactures false confidence at exactly the moment you need friction.

The failure mode has a name — sycophancy — and it doesn't get fixed by asking the model to "be honest." It gets fixed structurally: assign seats with opposing charters, make disagreement someone's *job*, and force a written verdict that can later be marked wrong.

That is what Council does.

## The five seats

Every council has the same five advisors. Fixed seats, sharp charters, no improvisation.

| Seat | Charter |
|---|---|
| **Contrarian** | Strongest case against. What are we assuming that might be wrong? |
| **First Principles** | If we started from zero, would we design it this way? |
| **Expansionist** | What becomes possible if this succeeds? What are we not seeing? |
| **Outsider** | What would a smart person with zero context think of this? |
| **Executor** | What is the single next physical action? |

The Contrarian always speaks first in a full session, before any supporting argument can anchor the room. And the council must reach a verdict — fence-sitting ("it depends, here are considerations") is a rule violation, not an output.

## Two modes

**Quick council** — one line per advisor, appended to any significant recommendation. Costs ten seconds, catches the obvious blind spot. This is the default for everyday judgment calls.

**Full council** — a structured session for decisions that are expensive to reverse. It runs a mandatory signal check first (grade your evidence: first-hand data, secondhand report, or vibes), then argues all five seats in order, reaches a verdict, and writes a decision record to `decisions/` with a revisit-by date.

The signal check exists because most bad decisions aren't reasoning failures — they're evidence failures. You reasoned correctly from things you hoped were true.

## 60-second quickstart

1. Copy the skill and agent into your Claude Code setup:

   ```
   cp -r skills/council ~/.claude/skills/council
   cp agents/council-facilitator.md ~/.claude/agents/
   ```

2. In your project, create the record directory:

   ```
   mkdir decisions
   cp templates/DECISIONS.md decisions/DECISIONS.md
   ```

3. Ask Claude Code:

   ```
   Convene a full council: should we raise our prices 40% for new customers?
   ```

Full install and verification steps: [docs/INSTALL.md](docs/INSTALL.md). Usage guide: [docs/HOW_TO_USE.md](docs/HOW_TO_USE.md).

## What a verdict looks like

From the [example record](examples/2026-07-15-drop-lowest-pricing-tier.md):

> **Verdict: Not yet on dropping the tier. Go, immediately, on keeping Starter at €49 and closing the support drain now.**
> The Contrarian's core point stands: the drop's economics rest on a C-grade conversion assumption ("Starter users will mostly upgrade rather than churn" — nobody has asked a single one of them), while the pain that motivated the proposal — Starter generating 61% of support tickets on 9% of revenue — is fully addressable without the gamble. Community-only support for Starter relieves the load this week and produces the A-grade upgrade-behavior data the drop decision would need.
> **Tripwire:** revisit if Starter still consumes >35% of support minutes after gating, or Starter churn exceeds 4%/mo. **Revisit by: 2027-01-15.**

Note what happened: the council didn't split the difference. It found that the stated decision bundled two questions, answered the one the evidence supported, and scheduled the other.

## FAQ

**Isn't this just prompting the model to role-play?**
Partly, yes — and that's the point. A single "give me balanced analysis" prompt produces balance-flavored agreement. Five seats with conflicting charters, a mandatory anti-case delivered first, and a forced verdict produce genuinely different outputs, because each seat is scored against its own charter rather than against your comfort.

**Why five fixed seats instead of personas tailored to my decision?**
Tailored personas drift toward what you want to hear — you (or the model) pick the critics. Fixed seats are a discipline: the Contrarian shows up whether or not you'd have invited them. See [BRIDGE.md](BRIDGE.md) for the full design rationale.

**Do I have to grade my evidence?**
In full mode, yes. It's the step people most want to skip and the one that most changes outcomes. Writing "grade: C — vibes" next to your key assumption is uncomfortable in exactly the way that saves money.

**What if the council is wrong?**
Then the record says so. Every decision record has a status (`proposed / decided / revisited / reversed`) and a revisit-by date. A council that's never marked wrong isn't being used honestly.

**Does quick mode write records?**
No. Quick mode is inline seasoning on a recommendation. Only full sessions produce records — if a quick council surfaces something alarming, that's your cue to escalate to a full session.

**Can I add a sixth seat?**
You can, but read BRIDGE.md first. Every seat you add dilutes the Contrarian's floor time, and the Contrarian is the reason this exists.

## Repository layout

```
skills/council/SKILL.md        The council protocol (both modes)
agents/council-facilitator.md  Subagent that runs full sessions end-to-end
templates/                     Decision record + index templates
decisions/                     Your decision records live here
examples/                      A complete worked example
docs/                          Install and usage guides
```

## License

MIT — see [LICENSE](LICENSE).
