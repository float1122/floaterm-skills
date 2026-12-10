---
name: ai-task-routing
description: >-
  Decide which engine and which session takes a job, by tier and data class, before spending the expensive model. Use before handing work to a subagent or when setting up cheap-first routing for chores, small edits, normal implementation and hard or security work.
---

# AI Task Routing

Principle: **route before you spend the expensive model.** The strongest model is for judgment, security, money, auth and deploy decisions. Everything else goes to the cheapest engine that is good enough, and the main model reads the result.

Full guide: `docs/guides/ai-routing.md`.

## Tiers
| Tier | Work | First choice |
|---|---|---|
| chore | translation, summary, classification, copy polishing, research cleanup | local or cheap model |
| small-edit | typo, wording, small bug, test top-up, docs | cheap coding engine |
| implementation | normal implementation, not money, auth, security or deploy | mid engine, then a separate review |
| critical | hard work, security, auth, payments, deploy scripts, irreversible changes | the main model, plus a separate reviewer |
| audit | full audit, long code read | a long-context engine |

Data class filters the engines (`public`, `internal`, `sensitive`, `secret`). `secret` goes to no engine except the main session.

## Routing a job
The routing table is a JSON file (see `examples/ai-route.json`). A dispatcher script that reads it comes in the next version; until then, route by hand with the same steps:

1. Pick the tier for the job and its data class (the tier's `data` field, else `internal`).
2. Walk the tier's `engines` in order and skip every engine whose `data_ok` does not list the data class. If none is left, handle the job in the main session.
3. A `local` engine: run `cmd args... "<instruction>"` with the body on stdin and take stdout as the answer. If it fails or prints nothing, go to the next engine.
4. A `handoff` engine: stop and hand the job over as its `how` says (for example to a subagent).
5. Note tier, engine, result and data class in your report. Never copy the instruction or the body into a log.

## Rules
- Every output from a cheap engine is untrusted: read the whole diff and rerun the tests before accepting it.
- Never put keys, tokens or passwords into any engine's prompt. Scan prompts and attached files before sending.
- A reviewer must not be the writer.
- Two failures on a cheap engine: move up a tier and say why in your report.
- To change the order, edit the JSON; there is no other policy in the script.

Tools: Bash (to run the engines' commands).
