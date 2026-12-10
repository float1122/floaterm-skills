# floaterm-skills

Small Claude Code skills split out of FloaTerm, packaged as a Claude Code plugin marketplace. One plugin per capability, one skill per plugin.

Some skills are pure procedure and work in any Claude Code session. Others drive FloaTerm itself and need the app running (tagged `api` in the marketplace). Design notes (not implemented features) live in [docs/design](docs/design): [INVENTORY.md](docs/design/INVENTORY.md) for what was split and why, [API-DESIGN.md](docs/design/API-DESIGN.md) for a proposed way to call the same functions without a skill, and [CORE-SLIM-DESIGN.md](docs/design/CORE-SLIM-DESIGN.md) for moving modules out of the app.

## Install

```text
/plugin marketplace add float1122/floaterm-skills
/plugin install <name>@floaterm-skills
```

Shell form:

```sh
claude plugin marketplace add float1122/floaterm-skills
claude plugin install <name>@floaterm-skills
```

Skills are namespaced by plugin: `/<name>:<name>`.

## Plugins

Works anywhere (procedure only):

| Plugin | What it does |
|---|---|
| work-weight | Decide a tradeoff by building two weights and comparing them |
| writing-commit-messages | Write a commit message in subsystem-prefix style |
| branch-review | Read-only review of the current branch, no code written |
| redact-secrets | Mask secret-shaped values before storing or sharing text |
| outbound-text-check | Block secrets, personal details and internal hosts before text leaves |
| context-handoff | Write a handoff note before compaction or restart |
| remote-host-setup | Set up another machine as a remote host (ssh, Tailscale, mailbox) |
| floaterm-install | Build and install FloaTerm from source, step by step |
| memory-search | Search the shared memory with the `mem` CLI (needs the CLI and DB) |
| muse-web-engine | Use a web chat AI through your own logged-in Chrome (CDP) as a light-LLM backend |
| [ai-task-routing](docs/guides/ai-routing.md) | Route each job to the cheapest good-enough engine by tier and data class |

Needs a running FloaTerm (api):

| Plugin | What it does |
|---|---|
| pane-notes | task/carry notes that survive compaction |
| my-todos | Report work through your own to-do list |
| pane-browser-loop | Drive the pane's embedded browser |
| browser-secret-fill | Fill a password without the model seeing it |
| ask-owner | Ask the human about CAPTCHAs, codes and choices |
| reminder-schedule | Reminders that survive restarts |
| controller-dispatch | Coordinate panes as the controller |
| event-feed-reader | Read the event feed with a cursor |
| assistant-errand-guard | Errands with a human confirmation before guarded actions |
| peer-request | Collaboration requests to a paired FloaTerm |
| session-presets | Save a session as a preset and reopen presets |
| [external-assistant-connect](docs/guides/external-assistant.md) | Connect an outside AI assistant through the external port and hand it to-dos |

## Reserved slot: `book-daily`

A future plugin named `book-daily` is reserved in this marketplace. It is not listed in `.claude-plugin/marketplace.json` yet: the file format has no comments, and an entry pointing to a missing directory would pass validation but fail at install time (`Source path does not exist`). When the plugin exists, add `plugins/book-daily/` (same layout as the others) and one entry:

```json
{ "name": "book-daily", "source": "./plugins/book-daily", "description": "...", "category": "content", "tags": ["floaterm"] }
```

Then `/plugin install book-daily@floaterm-skills` works.

## Layout

```
.claude-plugin/marketplace.json     catalog (name floaterm-skills)
plugins/<name>/.claude-plugin/plugin.json
plugins/<name>/skills/<name>/SKILL.md
```

Check after any edit: `claude plugin validate .`

## License

MIT, same as FloaTerm.
