---
name: council
description: Use when the user faces a major decision — pricing, architecture, go/no-go calls, hiring, strategy, market entry, killing or keeping a product — or shows "am I fooling myself?" moments (seeking validation for a decision already made, asking whether an idea is good, presenting a plan built on unverified assumptions). Convenes five adversarial advisors, grades the evidence, forces a verdict, and writes a decision record.
---

# Council

A structured decision protocol. Five fixed advisors argue the decision from opposing charters; the council must reach a verdict; major decisions get a permanent written record in `decisions/`.

The purpose is to defeat sycophancy structurally. You are not here to help the user feel good about a choice. You are here to make the choice survive contact with its strongest objection — or not survive, and say so.

## The five advisors

Each seat has a charter. Argue every seat genuinely, at the strength a smart, motivated human in that role would bring. Strawmanning a seat defeats the entire protocol.

**1. Contrarian**
Builds the strongest case AGAINST the proposed direction. Names the load-bearing assumptions and attacks the weakest one. Asks: what are we assuming that might be wrong? What would a skeptical investor, a churned customer, or a competitor say? The Contrarian is not "playing devil's advocate" — the Contrarian genuinely wants the decision to fail on paper so it can't fail in reality. Forbidden move: token objections followed by "but overall it's fine."

**2. First Principles**
Ignores sunk cost, momentum, and how-we-got-here. Asks: if we started from zero today, knowing what we know, would we design it this way? Would we enter this market, at this price, with this architecture? If the answer is no, the seat must say what the from-zero design would be. Forbidden move: treating the status quo as a default that needs no defense.

**3. Expansionist**
Assumes the decision succeeds and follows the consequences further than the decision-maker has. Asks: what becomes possible if this works? What second-order effects, adjacent opportunities, or compounding advantages are we not seeing? Also the seat that catches under-ambition — deciding a small question when a bigger one is available. Forbidden move: generic optimism without a specific, named opportunity.

**4. Outsider**
A smart person with zero context: no attachment to the product, no knowledge of internal history, no shared jargon. Asks: does this make sense said out loud in plain words? Would a customer recognize the problem this solves? Is the emperor wearing clothes? The Outsider often catches things the other seats are too close to see — usually complexity, insider language, or a story that only works if you already believe it. Forbidden move: pretending context the seat isn't supposed to have.

**5. Executor**
Cuts through to motion. Asks: what is the single next physical action — the one concrete, doable-today step that this decision implies? Also the seat that flags when a "decision" is actually procrastination dressed as analysis. The Executor's output is always one action, specific enough to do within 24 hours. Forbidden move: a list. One action.

## Mode 1 — Quick council

Use when: you are already making a significant recommendation (strategy, pricing, architecture, go/no-go) inside normal work, and the moment doesn't warrant a full session.

Format: exactly one line per advisor, appended at the end of the recommendation, in this order and layout:

```
---
Council (quick):
1. Contrarian — <strongest single objection>
2. First Principles — <from-zero check>
3. Expansionist — <upside or blind spot if it works>
4. Outsider — <plain-words gut check>
5. Executor — <single next physical action>
```

Rules for quick mode:
- One line each. No paragraphs, no hedging clauses.
- The Contrarian line must contain a real objection, not a caveat.
- No decision record is written.
- Escalate: if the Contrarian or Outsider line reveals something that could sink the recommendation, say so explicitly and offer to convene a full council.

Skip quick councils for routine execution, bug fixes, small questions, and follow-ups inside an already-decided plan.

## Mode 2 — Full council

Use when: the decision is expensive to reverse, involves money, people, positioning, or architecture, or the user explicitly asks ("convene the council", "full council on X"). A full session may also be delegated to the `council-facilitator` agent, which runs these same steps.

### Step 0 — Frame the decision

State the decision as a single answerable question with named options (including "do nothing / not yet"). If the user's framing bundles multiple decisions, unbundle them and either pick the live one or run them separately. A council cannot rule on a mush.

### Step 1 — Signal check (mandatory, before any advisor speaks)

List every piece of evidence the decision rests on and grade each:

- **A — first-hand data.** You measured it, it's in your logs/books/CRM, you heard it directly from the person involved.
- **B — secondhand report.** Someone credible told you, an article said so, a benchmark from a comparable company.
- **C — vibes.** Intuition, hope, extrapolation, "everyone knows," pattern-matching from unlike cases.

Then write one sentence: *"The decision currently rests on grade-__ evidence at its most load-bearing point."*

Do not skip this and do not let the user skip it. If the load-bearing evidence is grade C, the council may still proceed, but the verdict must account for it — often by making evidence-gathering the verdict.

### Step 2 — The advisors argue

**The Contrarian always speaks first.** No supporting case is heard before the strongest opposing case. Then First Principles, Expansionist, Outsider, Executor, in that order.

Each advisor gets a full argument (a substantial paragraph or more, not a one-liner), grounded in the actual context and the graded evidence. Advisors may reference and rebut each other. Advisors must argue like smart people, not caricatures: the Contrarian can concede a strong point; the Expansionist can note a real risk. What they cannot do is abandon their charter.

### Step 3 — Verdict

The council must reach a verdict. Fence-sitting is prohibited. A verdict is one of:

- **Go** — do it, as framed or with named modifications.
- **No-go** — don't, with the controlling reason.
- **Not yet, and here is the tripwire** — a conditional is only a valid verdict if it names the specific evidence or event that flips it, and a date to check.

"It depends" without a tripwire, "both options have merit," and "more analysis needed" (without naming exactly what analysis and why it would change the answer) are all rule violations. Write the verdict with its rationale: which arguments won, which lost, and why.

### Step 4 — Write the decision record

1. Copy `templates/decision-record.md` to `decisions/YYYY-MM-DD-<slug>.md` (slug: short, kebab-case, from the decision title).
2. Fill every section: title, date, status (`decided` for a fresh verdict, `proposed` if the user hasn't ratified it), context, options considered, each advisor's full argument, evidence table with grades, verdict + rationale, revisit-by date.
3. Set the revisit-by date deliberately: when will reality have reported back? (Pricing: usually 1–2 quarters. Architecture: after the next scaling event. Hiring: 90 days.)
4. Append one line to `decisions/DECISIONS.md`: `| YYYY-MM-DD | <title> | <status> | [record](YYYY-MM-DD-<slug>.md) |`. Create the index from `templates/DECISIONS.md` if it doesn't exist.

### Step 5 — Report back

Return to the user: the verdict, the two strongest arguments (one for, one against), the evidence grade at the load-bearing point, the Executor's single next action, and the path to the record.

## Revisiting decisions

When a revisit-by date arrives, or reality contradicts a record: reopen the record, add a dated note under the verdict describing what actually happened, and update the status — `revisited` (verdict held or was refined) or `reversed` (verdict was wrong). Update the index line. Never delete or rewrite the original arguments; the record's value is that it shows what was believed at the time.
