---
name: work-weight
description: >-
  Decide a tradeoff by building two weights and comparing them. Use when the user says work weight or asks to decide, choose, weigh options, 'should we ...?', 'A or B?', 'now or later?'.
---

# Work Weight

Build two weights, put them on a scale, find the balance, decide.

## When to use
Any decision with a real tradeoff: do vs. don't, A vs. B, now vs. later, build vs. buy. Skip trivial or already-settled choices.

## Steps
1. **Frame.** State the decision in one sentence and name the two sides (Do / Don't, or Option A / Option B). Not doing it is a side with its own costs.
2. **Fill both weights.** List concrete items per side covering benefit, cost, risk, reversibility, time, who is affected. Score each 1 (light) to 5 (heavy). Each item is a reason to pick that side.
3. **Sum** each side.
4. **Find the balance.** Can a smaller or staged version shift the scale? Is one side dominated by a single heavy item? Is that item a fact or a guess? Check it if cheap.
5. **Uncertainty.** Name the one item that would flip the decision if wrong, and how likely that is.
6. **Decide.** Pick the heavier side or the staged variant. Totals within 1-2 points: prefer the more reversible side.

## Rules
- Items are concrete ("adds 2 days of work"), never vague ("complexity").
- Do not score the same fact twice on one side.
- Score what happens, not what you prefer. Write both sides before summing.
- Look up facts you can look up instead of guessing.

## Output
```
### Decision: <one sentence>

| <Side 1> (item) | score |
|---|---|
| ... | n |

| <Side 2> (item) | score |
|---|---|
| ... | n |

Totals: <a> vs <b>
Flip risk: <item> (<likelihood>)
Decision: <side or staged variant> because <one line>
```
