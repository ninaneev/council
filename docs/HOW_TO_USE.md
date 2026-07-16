# Using Council

## When to convene

Convene a council when the decision is expensive to reverse or when you notice yourself seeking agreement rather than judgment. Concretely:

- **Pricing** — new tiers, raises, discounts, killing a tier.
- **Architecture** — build vs buy, rewrite vs refactor, platform bets.
- **Go/no-go** — launches, market entry, partnerships, killing a product.
- **Hiring** — first hire in a function, firing, contractor vs employee.
- **Strategy** — positioning changes, ICP changes, pivots.
- **"Am I fooling myself?" moments** — you've already decided and you're collecting reasons; you keep re-asking the same question hoping for a different answer; your plan rests on something you hope is true.

Do **not** convene for routine execution, bug fixes, reversible experiments, or steps inside an already-decided plan. A council on everything is a council on nothing.

## Quick vs full

**Quick council** happens automatically: whenever Claude makes a significant recommendation, five one-liners appear at the end — one per seat. Cost: seconds. Read the Contrarian and Outsider lines even when you skim the rest; that's where the sting lives. If a quick-council line alarms you, escalate: "convene a full council on that."

**Full council** is for the decisions above. Invoke it explicitly:

```
Convene a full council: <your decision question>
Context: <numbers, constraints, options, history — everything relevant>
```

Or delegate it to run as a subagent while you keep working:

```
Have the council-facilitator run a full session on: <question + context>
```

The more real numbers you provide, the better the session. A council arguing over vibes will tell you so — the signal check grades your evidence before anyone argues, and thin context earns C grades, which the verdict must then account for.

## How to read a verdict

A valid verdict is one of three shapes:

- **Go** — proceed, possibly with named modifications. Check *which* modifications; they're often the real output.
- **No-go** — with the controlling reason. If you disagree, attack the controlling reason specifically, not the conclusion.
- **Not yet + tripwire** — the only legitimate conditional. It names the exact evidence or event that flips the answer and the date it will be checked. A "not yet" without a tripwire is fence-sitting and violates the protocol — call it out and demand the tripwire.

When reading a record, go in this order:

1. **Verdict** — what and why.
2. **Signal check** — find the load-bearing evidence and its grade. A confident verdict on C-grade evidence should itself be about gathering evidence; if it isn't, be suspicious.
3. **Contrarian's argument** — this is the section you're paying for. If the verdict is "go" and the Contrarian's best point wasn't answered in the rationale, the session was theater. Push back.
4. **Executor's action** — do it within 24 hours or admit the decision wasn't real.

The council decides on paper; you decide in reality. Overruling a verdict is allowed — but write your overrule and reasoning into the record's verdict section. Future-you deserves to know it was overruled, and why.

## Revisiting decisions

Every record carries a **revisit-by date**. This is the mechanism that makes the whole system compound: predictions get checked against outcomes, and your judgment (and the council's) gets calibrated.

When a date comes due — or when reality contradicts a record early:

```
Revisit the decision record decisions/2026-07-15-drop-lowest-pricing-tier.md.
What actually happened: <outcomes, numbers>
```

Claude will add a dated note under "Revisit notes," update the status (`revisited` if the verdict held or was refined, `reversed` if it was wrong), and update the index line in `decisions/DECISIONS.md`. Original arguments are never edited — the record's value is that it shows what was believed at the time, not a retouched history.

A useful monthly habit: open `decisions/DECISIONS.md`, scan for overdue revisit dates, and clear them. A pile of `decided` records with no `revisited` or `reversed` among them means you're writing records but not learning from them.

## Getting good sessions

- **Frame one question.** "Should we raise prices and also redo the website and maybe hire?" gets unbundled or bounced.
- **Include the option you're avoiding.** If "shut it down" is quietly off the table, say so — the council will notice anyway.
- **Don't pre-argue.** State facts and options, not your case. The seats exist to build the cases.
- **Label hopes as hopes.** The signal check will do it for you, but you'll get sharper arguments if the context is honest going in.
