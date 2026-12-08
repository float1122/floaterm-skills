# API design: skills as standalone calls

Goal: every skill that wraps a FloaTerm function can also be called without a skill, through an API that attaches to FloaTerm, and as MCP. Design only; nothing here is implemented.

## 1. What exists in the source today

Read from the public repository (MCP helper, control server, MCP registration, controller rules).

| Piece | Where | What it does |
|---|---|---|
| MCP server `floatterm-mcp` | `float/mcp/main.swift` | stdio JSON-RPC MCP server. `tools/list` returns the 72 tools only when `FLOATTERM_PANE_ID` is set (inside a pane); outside a pane it lists none. Each `tools/call` is forwarded to the socket. |
| Control socket | `macos/Sources/Features/Float/Browser/FloatControlServer.swift` | Unix socket `~/Library/Application Support/FloatTerm/control.sock`, mode 0600. One request line per connection: `{"pane": "<pane uuid>", "tool": "<name>", "args": {...}}`. Reply line: `{"ok": true, "text": "...", "image": "<png path>"}` or `{"ok": false, "error": "..."}`. |
| Caller check | `FloatPeerAuth.verdict` (`FloatProcessTable.swift`) | The kernel reports the caller's PID (`LOCAL_PEERPID`). The call is allowed only if that process sits in the claimed pane's process tree below the recorded shell, with a trusted Claude executable in between. A claimed pane id alone is not enough. |
| Controller gate | `FloatController.isAuthorized` | Controller tools (`todo_add`, `panes_list`, `pane_send_text`, `events_since`, `peer_*`, `remote_*`, ...) are refused unless the calling pane is the designated controller. |
| Dispatch | `FloatBrowserControl.run` | Routes by tool family: notes, schedule, todo-mine, assistant, controller, then browser tools. Browser outputs are scrubbed of values filled by `browser_fill_secret`. |
| Registration | `FloatMCPRegistration.swift` | Runs `claude mcp add --scope user floatterm-browser -- <app>/Contents/MacOS/floatterm-mcp` for every login profile. |
| Memory CLI | `float/mem/mem` | Local CLI (`search`, `recall`, `expand`, `topic`, `retire`, `config`, `secret-check`, ...). Does not use the socket. |

### Mismatch to resolve first
The request describing the target API mentions `~/Library/Application Support/FloatTerm/api.sock`, `/v1/tools/<tool>`, and bearer app tokens with scopes created in "Settings > connected apps". **None of these exist in this checkout** (searched the app sources, the MCP helper and the docs for `api.sock`, `/v1/`, and token-scope code; only redaction and test code mention "bearer"). Either that API lives in a build that is not in this repository, or it is planned. This document therefore (a) maps skills to the tools that do exist, and (b) describes the API in the requested shape as a proposal. Verify against the maintainers' build before building on section 4.

## 2. Skill to tool map

"Exists" means reachable today through MCP inside a pane (and thus through `control.sock` for a process in that pane's tree). "Gap" refers to section 3.

| Plugin | Function | Existing tool / CLI | Scope class | Gap |
|---|---|---|---|---|
| pane-notes | notes | `note_set`, `note_delete`, `note_list`, `notes_all` | pane; `notes_all` controller | G1 |
| my-todos | own to-dos | `todo_mine_list`, `todo_mine_add`, `todo_mine_update` | pane | G1 |
| pane-browser-loop | browser | 24 `browser_*` tools | pane | G1, G9 |
| browser-secret-fill | origin-bound fill | `browser_fill_secret` | pane | G1 |
| ask-owner | ask human | `browser_ask_owner`, `browser_owner_reply` | pane | G1, G8 |
| reminder-schedule | reminders | `schedule_add`, `schedule_list`, `schedule_cancel` | pane (`target` controller) | G1 |
| controller-dispatch | coordination | `todo_add/update/list/done_list/delete/restore`, `panes_list`, `pane_send_text`, `pane_open`, `pane_close`, `pane_set_role`, `pane_resume`, `sessions_restore_all`, `app_apply_update` | controller | G1 |
| event-feed-reader | events | `events_since` | controller | G1 |
| permission-prompt-triage | answer dialogs | `pane_answer_prompt`, `pane_prompt_ask_owner` | controller | G6 (classify only) |
| assistant-errand-guard | errands | `assistant_confirm` + browser tools | pane (assistant role) | G1, G8 |
| peer-request | peers | 9 `peer_*` tools | controller | G1 |
| remote-host-setup | remote hosts | `hosts_list`, `remote_send`, `remote_replies`, `remote_cdp` | controller | G1 |
| session-presets | presets | `preset_save_session` (pane), `presets_list`, `preset_launch`, `preset_create`, `presets_reload` (controller) | mixed | G1 |
| memory-search | recall | `mem search/recall/expand/topic/retire` (CLI) | local file access | G4 |
| context-handoff | handoff note | `note_set` / `note_delete` | pane | none |
| redact-secrets | masking | none as a tool (rules live in `memcore/redact.py`; the CLI has no `redact` command) | none needed | G5 |
| outbound-text-check | outgoing check | `mem secret-check` (stdin JSON `{texts, secrets}`, answers `{ok, blocked, rule}`) | local | G5 |
| floaterm-install, free-llm-pipeline, work-weight, writing-commit-messages, branch-review | procedures | none (pure skills) | none | none |

## 3. Gaps (new endpoints needed, not implemented)

- **G1 Caller outside a pane.** `control.sock` requires a pane id and a Claude process in that pane's tree. A standalone app (script, other agent, CI helper) has neither. Needs a second listener (`api.sock`, same directory, mode 0600) that authenticates by token instead of process ancestry.
- **G2 Token store and scopes.** App tokens: random value shown once, stored hashed, with name, scope list, optional expiry and allowed-pane list; created and revoked in Settings; every call logged to the event feed without arguments. Proposed scopes: `notes`, `todo.mine`, `browser`, `owner.ask`, `schedule`, `assistant`, `presets.self`, and controller scopes `controller.panes`, `controller.todo`, `controller.events`, `controller.peers`, `controller.remote`, `controller.presets`, `controller.prompts`. A token never gets more than the human ticked; controller scopes also require the human to have designated a controller pane.
- **G3 Pane binding.** Pane-scoped tools need a target pane. A token carries its allowed pane ids (or a role), and the request names one with a `pane` field; a call without a match is refused. Role-based binding survives pane id changes after restart.
- **G4 Memory as a tool.** Add `memory_search`, `memory_recall`, `memory_expand` over the same code as the CLI so apps need no file access to the DB.
- **G5 Pure checks as tools.** Add `text_check` (same rules as `secret-check`) and `text_redact` (rules of `redact.py`), stateless and side-effect free; they can be offered under a `text.check` scope that never touches panes.
- **G6 Read-only prompt classification.** `prompt_classify(text)` returning the risk category from the permission-prompt rules without pressing anything, so standalone callers and the skill agree.
- **G7 Versioning and errors.** `/v1` prefix; map `{ok:false}` to HTTP 4xx/5xx (`401` bad token, `403` scope or controller refusal, `404` unknown tool or pane, `409` busy pane, `504` main-thread stall busy reply); keep the body shape `{ok, text, error, image}`.
- **G8 Long waits.** `browser_owner_reply` and `assistant_confirm` wait up to 10 minutes. Over HTTP: accept `timeout_ms`, return `504` with a retry hint, or offer polling by request id.
- **G9 Images.** Tools return a PNG file path. Over the API return base64 in `image` or a short-lived `GET /v1/files/<id>`; never expose arbitrary paths.
- **G10 MCP for non-pane clients.** `floatterm-mcp` exposes no tools without `FLOATTERM_PANE_ID`. A token-based mode (`FLOATTERM_API_TOKEN`) would let any MCP client use the granted scopes; `tools/list` should then show only tools inside the token's scopes.

## 4. Proposed HTTP shape (in the requested form)

Transport: HTTP/1.1 over the Unix socket `~/Library/Application Support/FloatTerm/api.sock` (mode 0600, no TCP listener).

```
POST /v1/tools/<tool>
Authorization: Bearer <app token>
Content-Type: application/json

{ "pane": "<pane id or role>", "args": { ... } }      # "pane" only for pane-scoped tools
```
Response: `200 {"ok":true,"text":"...","image":"<base64>"}` or an error status with `{"ok":false,"error":"..."}`. `GET /v1/tools` lists the tools the token may call (name, description, input schema), generated from the same table the MCP helper uses so the two never drift. Same function, same refusal rules as the MCP path: the API is another front door to `FloatBrowserControl.run`, not a second implementation.

Example (shape only): `curl --unix-socket "$HOME/Library/Application Support/FloatTerm/api.sock" -H "Authorization: Bearer $TOKEN" -d '{"pane":"builder","args":{"slot":"task","key":"next","value":"run tests"}}' http://localhost/v1/tools/note_set`.

## 5. Skill and API relationship

- A skill is the procedure (when to call what, in which order, what to avoid). The API is the function. Skills tagged `api` name their tools; once the API exists, each skill's "Requires" line can say "or call `/v1/tools/<tool>` with a token holding scope X".
- Pure skills (`redact-secrets`, `outbound-text-check`, `permission-prompt-triage`) keep working with no app. Their API twins (G5, G6) are optional conveniences for non-Claude callers.
- MCP: inside a pane nothing changes (the app already registers `floatterm-browser`). A plugin shipping its own `.mcp.json` for that server is not proposed: it would duplicate the app's registration. Revisit only with G10.

## 6. Security notes for the future listener

- Tokens: 256-bit random, hashed at rest, shown once, per-token scopes and expiry, revocable, constant-time compare.
- Unix socket only; peer UID must equal the app's UID.
- Rate limit and size limit as in the existing control socket (request size cap, read timeout).
- Keep the secret-fill invariants: no secret value ever returned; `browser_eval` refusal after fills applies to API callers too; peer text stays untrusted data.
- Log tool name, token name and outcome only; never arguments.
