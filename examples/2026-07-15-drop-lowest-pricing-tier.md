# Should we drop our lowest pricing tier (€49 Starter)?

- **Date:** 2026-07-15
- **Status:** decided
- **Decision owner:** Marta Osei, founder, Loomfield (scheduling software for physiotherapy clinics)
- **Revisit by:** 2027-01-15

## Context

Loomfield sells at three tiers: Starter €49/mo (single practitioner), Clinic €149/mo (up to 8 practitioners), Group €399/mo (multi-location). 312 paying accounts: 187 Starter, 104 Clinic, 21 Group. MRR €33,900.

The question surfaced because the team (Marta + two engineers + one part-time support contractor) is drowning in support. A ticket audit over the last 90 days shows Starter accounts generated 61% of tickets while contributing 9% of revenue (€9,163 of MRR sits in Clinic+Group renewal-risk accounts that got slow responses during Starter-driven backlogs — two of them flagged response time in renewal calls). The proposal on the table: sunset Starter, migrate willing accounts to Clinic at a 20% legacy discount, and refocus the product on multi-practitioner clinics.

## Options considered

1. **Drop Starter** — sunset over 90 days, offer Clinic at €119 legacy pricing, accept churn from the rest.
2. **Keep Starter, raise it** — reprice to €79 and see who stays.
3. **Keep Starter, cut its cost-to-serve** — community-only support (no ticket SLA), keep price at €49.
4. **Do nothing** — absorb the support load, hire a second support contractor (~€1,400/mo).

## Signal check — evidence grading

| Evidence | Grade | Notes |
|---|---|---|
| Starter = 61% of tickets, 9% of revenue | **A** | Direct from the helpdesk export and Stripe. Solid. |
| Two Clinic/Group accounts flagged slow support in renewal calls | **A** | Heard directly by Marta on the calls. |
| "Starter users will mostly upgrade rather than churn if we cut the tier" | **C** | Nobody has asked a single Starter customer. Extrapolated from one anecdote (a solo physio who upgraded after hiring an associate). |
| "Solo practitioners aren't our ICP and never expand" | **B/C** | 14 of 104 Clinic accounts started on Starter (A-grade fact pulled during the session) — which *contradicts* this claim. 13% of the Clinic base is upgraded Starters. |
| Competitors (Clinio, PhysioDesk) have no sub-€100 tier | **B** | True from their public pricing pages, but their positioning and funnel differ; weak transfer. |

**Load-bearing point:** the upgrade-vs-churn behavior of 187 Starter accounts if the tier disappears — grade **C**. The revenue math of dropping the tier only works if ≥25% convert to Clinic; we have no first-hand basis for any conversion number.

## The council

### Contrarian — strongest case against

The proposal treats two different problems as one. Problem A: Starter costs too much to serve. Problem B: Starter revenue is small. Dropping the tier "solves" both, but only Problem A is actually hurting us — €2,800/mo of MRR is not what's threatening the Clinic renewals; the ticket backlog is. And the drop only pencils out on a conversion assumption we graded C. Run the pessimistic case: 10% convert (19 accounts × €119 = €2,261) and 90% churn — we lose ~€6,900 MRR net, plus 168 practitioners who now tell other physios that Loomfield abandoned solo practices. In a referral-driven vertical, that's not a rounding error. Worse: the B/C-graded claim that solo practitioners "never expand" is contradicted by our own data — 13% of today's Clinic base started on Starter. Killing Starter doesn't just cut a tier; it cuts the top of the funnel that produced one in eight of our best accounts. We are proposing to amputate a limb because it itches.

### First Principles — from zero

Starting Loomfield today, would we build a €49 single-practitioner tier? Honestly — probably yes, but not *this* one. The clinic market in physio is entered through individuals: solo practitioners join clinics, found clinics, and recommend software upward. A from-zero design would keep a cheap solo entry point but make it structurally cheap to serve: self-serve onboarding, community support, no custom requests, and an in-product upgrade path that triggers when a second practitioner is added. What we would *not* build from zero is a €49 tier with the same white-glove ticket support as €399 accounts — that's an artifact of history (Starter came first, support habits never changed), not a design. The from-zero answer isn't "no cheap tier"; it's "no expensive-to-serve cheap tier." That points at option 3, not option 1.

### Expansionist — if this works

Steelman the drop: if we cut Starter and it goes well, we become a focused mid-market clinic product — cleaner roadmap, support load down ~60%, team attention on the 21 Group accounts where expansion revenue lives (multi-location groups are consolidating in this market; three of our Group accounts acquired a clinic in the past year). That focus is genuinely valuable and shouldn't be dismissed. But notice the bigger question hiding here: the real opportunity isn't *removing* the bottom of the ladder, it's *instrumenting* it. 14 Starter→Clinic upgrades happened with zero product effort — no upgrade prompts, no usage-based nudges. If Starter were rebuilt as a deliberate pipeline (self-serve, community-supported, upgrade-triggered), it becomes our cheapest acquisition channel in a vertical where paid acquisition is expensive and trust-driven. The council is being asked "should we cut the tier?" when the more valuable question is "why is our funnel's top unmanaged?"

### Outsider — zero context

Said out loud: "Our cheapest customers ask too many questions, so we're going to fire all of them and hope a quarter of them pay us triple instead." A smart stranger winces at the second half of that sentence, not the first. The first half is a normal, boring business problem with a normal, boring fix — every software company on earth gates support by plan. The second half is a bet, and when I ask what the bet rests on, the answer is "we haven't asked any of them." Also, an outsider notices the emotional texture: the team is exhausted, and "kill the tier" is what exhaustion sounds like when it writes strategy. Fix the exhaustion directly; don't let it hold the pen on pricing.

### Executor — next physical action

Today: change the Starter plan's support policy — route Starter tickets to a "community & docs first" queue with a 5-business-day SLA, announce it in-app with honest wording and a link to the new help center category. It is reversible, takes one afternoon, relieves the actual pain this week, and starts generating the A-grade behavioral data (do Starter users tolerate it? upgrade? churn?) that the drop decision would need.

## Verdict

**Not yet on dropping the tier. Go on option 3, immediately: keep Starter at €49 and close the support drain now.**

The Contrarian's core point stands and nobody successfully rebutted it: the drop's economics rest on a C-grade conversion assumption, while the pain that motivated the proposal — support load endangering Clinic/Group renewals — is fully addressable without the gamble. First Principles and the Executor converge on the same move from different directions: make the cheap tier cheap to serve. The Expansionist's reframe is accepted as follow-up work: treat Starter as a managed funnel, not a legacy burden (14 of 104 Clinic accounts came up through it).

**Tripwire:** revisit the drop question if, by 2027-01-15, Starter still consumes >35% of support minutes after the support gating, or Starter logo churn exceeds 4%/mo under the new policy (signal that the tier is only retained by hand-holding). By then we will also have six months of A-grade data on Starter upgrade behavior to price the drop scenario properly.

**Revisit by:** 2027-01-15 — check ticket share, Starter churn, and Starter→Clinic upgrades under the new support policy.

## Revisit notes

*(empty — first revisit due 2027-01-15)*
