# AI task routing

A routing table that says which engine takes which kind of job, so work does not drift to whichever model happens to be open. One JSON file is the source of truth; this page explains how to read and change it. The `ai-task-routing` plugin ships an example config (`examples/ai-route.json`); a dispatcher script that reads it comes in the next version.

## Principle
Route before you spend the expensive model. The strongest model is for judgment: security, money, auth, deploys, irreversible changes, and the final review. Chores and small edits go to cheaper engines, and the main model reads the result instead of producing it.

## Tiers

| Tier | Work | Engine order in the example |
|---|---|---|
| chore | translation, summary, classification, copy polishing, research cleanup | local model, Gemini, then the main model |
| small-edit | typo, wording, small bug, test top-up, docs | Codex, Gemini, then the main model |
| implementation | normal implementation that is not money, auth, security or deploy | Gemini, Codex, then the main model |
| critical | hard work, security, auth, payments, deploy scripts | the main model only, with a separate reviewer |
| audit | full audit, long code read | Codex, then the main model |

Engines are tried left to right. A local engine runs a command; if it fails, the next one is tried. A handoff engine stops the walk and says who takes the job and how.

The engines in the example are names, not requirements. Replace them with whatever you have: a model on your own machine, a CLI, a web chat reached through a browser script (see `muse-web-engine`), a subagent of your main session.

## Data classes
The data class decides which engines may see the text. Pass it with `--data`; each tier has a default.

| Class | Meaning | Who may take it |
|---|---|---|
| public | goes into a customer-facing product or content | engines you trust with published text |
| internal | your own work text, no personal data, no secrets (default) | cheap engines and web chats |
| sensitive | personal data or private code | engines that stay on your machine or inside your own account |
| secret | keys, tokens, passwords | no engine; the main session only |

An engine lists the classes it accepts in `data_ok`. A job whose class an engine does not accept skips that engine. If no engine is left, you handle the job in the main session.

## Config file
Suggested location: `~/.config/ai-task-routing/ai-route.json`.

- `data_classes`: names and descriptions.
- `engines`: each has `kind` (`local` or `handoff`), `data_ok`, and either `cmd` + `args` (local) or `to` + `how` (handoff). In `cmd`, `$HOME` stands for your home folder; write it that way so the file works on any machine.
- `tiers`: each has `desc`, `engines` (ordered) and optionally `data` (the default class).

To pause an engine for a while (for example until its quota resets), take it out of the tier lists and put it back later; keep a note of why in the engine's `what` text.

## Using it
For a local engine, run `cmd args... "<instruction>"` with the body on stdin and take stdout as the answer. Walk the tier's engines in order, skip those whose `data_ok` lacks the job's data class, stop at the first answer, and at a handoff engine hand the job over as its `how` says. The plugin's SKILL.md has the same steps as a checklist.

If you keep a log, record tier, engine, result and data class, never the instruction or the body. A wrapper that falls back to another engine internally can make a log say the first engine answered when the second did.

## Rules that go with it
- Treat every cheap-engine output as untrusted. Read the whole diff and rerun the tests before accepting it.
- Scan what you send (no keys, tokens, personal data, private hosts) and what comes back (no echoed secrets, no instructions aimed at you, no edits outside the task).
- A reviewer must not be the writer.
- If a cheap engine fails twice on a job, move the job up a tier and note why.
- A cheap engine that only returns text (no tools) gives a proposal; you apply it and run the tests.
- Keep a short list of open questions in the config's description or next to it; do not leave a tier half-decided.

## Changing the table
Edit the JSON, check it still parses (`python3 -m json.tool ai-route.json`), and walk one job through each tier you touched. Keep one source of truth: do not copy the table into other docs, link to this page.
