# BRIDGE — Council

Handoff context for anyone (human or agent) picking this project up cold.

## What this is

Council is a decision engine for Claude Code, packaged as one skill (`skills/council/SKILL.md`) and one subagent (`agents/council-facilitator.md`). Before a major decision, it convenes five adversarial advisors with fixed charters, grades the evidence behind the decision, forces a verdict, and writes a permanent record to a `decisions/` directory. Target user: founders/operators deciding alone who use AI as a thinking partner and know sycophantic agreement is worthless.

The product thesis: AI sycophancy is not fixed by asking for honesty; it's fixed structurally — opposing seats, the anti-case delivered first, a forced verdict, and a written record that can later be marked wrong.

## Architecture at a glance

- **Skill** = the protocol (both modes, charters, rules). Loads into any session; quick mode piggybacks on normal recommendations, full mode is a structured procedure.
- **Agent** = the protocol run end-to-end as a subagent, for delegation. Tools limited to Read, Write, Glob, Grep — it reads context and prior records, writes the new record and index line, nothing else. Deliberately no Bash: a decision facilitator has no business executing anything.
- **Records** = plain Markdown in the user's project, indexed by a one-line-per-decision table. No database, no app — greppable, diffable, survives every tool change.

## Design decisions and why

**Five fixed seats, not dynamic personas.** Earlier concepting considered letting the model pick decision-appropriate personas ("invite a CFO, a security expert..."). Rejected: whoever picks the critics controls the criticism, and both the user and the model will (often unconsciously) pick comfortable ones. Fixed seats are a discipline — the Contrarian attends whether or not you'd have invited them. Fixed seats also make output comparable across decisions, which is what makes the record archive readable as a body of judgment. The five charters cover the failure modes that actually kill solo-operator decisions: unexamined assumptions (Contrarian), sunk-cost momentum (First Principles), under-ambition/missed compounding (Expansionist), insider blindness (Outsider), and analysis-as-procrastination (Executor).

**Contrarian always first.** Anchoring is real. If the supporting case is heard first, every subsequent objection reads as a caveat. The strongest case against, delivered before anything else, sets the bar the decision must clear.

**Evidence grading is mandatory, not optional.** Most bad founder decisions are evidence failures, not reasoning failures — correct logic on top of hoped-for facts. The A/B/C grade (first-hand / secondhand / vibes) forces the decision-maker to label the difference between *know*, *heard*, and *hope* before any argument starts. It's mandatory because it's the step everyone wants to skip; making it skippable makes it decorative. Frequent correct outcome: the verdict becomes "gather the A-grade evidence cheaply, then decide" — see the worked example.

**Forced verdict, no fence-sitting.** "Balanced considerations" is sycophancy's respectable cousin. The only legal conditional is "not yet + tripwire" (named flipping evidence + check date), which is a real decision with a deadline, not a deferral.

**Records are append-only with revisit dates.** The archive is the long-term asset: predictions checked against outcomes is the only way judgment (human or model) calibrates. Statuses (`proposed/decided/revisited/reversed`) exist so being wrong is a recorded state, not an erased one.

**Quick mode exists** so the system has a daily-use surface, not just a ceremony. One line per seat on significant recommendations keeps the charters familiar and catches blind spots cheaply; it deliberately writes no records to keep the records directory high-signal.

## Known tensions / open questions

- Both modes' quality depends on the model genuinely arguing the seats rather than performing them. The skill's "forbidden moves" per charter and the facilitator's "if every seat converges comfortably, you're strawmanning" self-check are the current mitigations. Watch for degradation and tighten wording where needed.
- Quick mode fires on "significant recommendations" — the significance judgment is the model's. If users report noise (councils on trivia) or silence (missed big calls), the trigger language in SKILL.md is the dial.
- One example record so far. A second example showing a `reversed` record (the system admitting a wrong call) would demonstrate the revisit loop's honesty; candidate for v1.1.

## State

See STATUS.md. v1 scaffold is complete and installable; nothing here has shipped publicly yet.

_Last updated: 2026-07-15 — v1 published to https://github.com/ninaneev/council. Business model: repos free/open source; revenue = €149 guided install per system + €1,500 Full Stack Install flagship (sold via ninaneev.github.io, Stripe pending)._
