# FloaTerm module inventory

Source: the public FloaTerm repository (read-only checkout). Method: every Swift file in the Float feature folder and its Browser subfolder (139 files) was assigned to exactly one module by a script (no file left over), and the first doc comment of each was read; the MCP helper, the memory CLI modules, the docs and the free pipeline README were read in more depth (see the Depth column).

**Result: 40 modules found, 38 read, 2 not read** (M39 upstream terminal core and M40 upstream macOS UI are the Ghostty fork's own code; only counted, not opened). Of the 38 read, 7 were read at code level or in full (M03 partly, M19, M23, M26, M27 partly, M35, M36), the rest at header-comment or documentation level. Header-level means purpose and boundaries are known, not every branch of the code.

Skill candidates: 20 plugins result from these modules (section 3). Module counts: 24 modules contribute at least one skill, 15 do not.

## 1. Modules by source

| Module | Purpose | Skill candidate | Reason / plugin | Depth |
|---|---|---|---|---|
| M01 accounts-and-login | Claude Code logins per pane: profiles, OAuth token storage, account switching, cloud connect. | no | App-internal state (Keychain, profile dirs, restarts). A skill would only restate human-only steps; logins are the human's job. | header |
| M02 claude-process-recovery | Detect a dead Claude in a pane, resume it, restore sessions, process-tree discovery. | no (API only) | Needs live process table and panes. Exposed as `pane_resume`, `sessions_restore_all`; covered inside `controller-dispatch`. | header |
| M03 auto-compact-and-tuning | Idle pane over a context threshold gets a handoff request, then /compact. | yes (part) | Procedure of a good handoff is portable: `context-handoff`. The scheduler itself is app code. | code (first 60 lines) |
| M04 claude-code-bridge-and-install-glue | Installs hooks/status line into Claude settings, registers the MCP server, CLI flag builder, shell env. | no | One-time app glue touching user settings; not a reusable procedure. | header + MCPRegistration body |
| M05 controller-and-pane-control | Controller designation and the tools that open/close/role/resume panes; subagent counting; stall rules. | yes (API) | `controller-dispatch`. Needs the app and the controller role. | header + auth rule |
| M06 permission-prompt-answering | Parse another pane's permission dialog and answer or escalate with a hash check. | yes (hybrid) | Classification rules are portable: `permission-prompt-triage`. Pressing the key is API-only. | header + docs |
| M07 notes | task/carry notes in the memory DB, shown again after compaction. | yes (API) | `pane-notes`. | header + docs |
| M08 todos | To-do store, controller tools, per-pane `todo_mine_*`, delivery rules. | yes (API) | `my-todos` (pane side), controller side inside `controller-dispatch`. | header + docs |
| M09 schedule | Reminders that survive restarts, delivered when the pane is idle. | yes (API) | `reminder-schedule`. | header + docs |
| M10 event-feed-and-notifications | Event feed with cursor, macOS notifications, owner alert lines. | yes (API) / no | Feed reading: `event-feed-reader`. Notifications/alerts are UI glue: no. | header + docs |
| M11 presets-and-layout | Launch presets, session-to-preset, menu, saved window/tab/split layout and restore. | yes (API) / no | Presets: `session-presets`. Layout save/restore is native UI: no. | header + docs |
| M12 memory-engine-app-side | App side of memory: feeding events, dream trigger, tagger model download/servers, memory window. | no | App wiring, model download and UI. The CLI part is M24-M28. | header |
| M13 assistant-mode | Assistant panes, click guard, `assistant_confirm`, kind modes. | yes (API) | `assistant-errand-guard`. Guard itself is app code. | header + docs (ASSISTANT.md) |
| M14 peer-messenger | Signed Floaterm-to-Floaterm messages over Tailscale with pairing and two checks. | yes (API + part) | `peer-request`; the check rules are portable: `outbound-text-check`. Networking/crypto stays in the app. | header + docs (PEERS.md) |
| M15 remote-hosts | hosts.json, ssh liveness, jsonl mailbox, remote Chrome tunnel. | yes (setup + API) | `remote-host-setup` (pure procedure). Tools are controller API. | header + docs (REMOTE.md) |
| M16 owner-ask-and-notify | Ask the human in-app and via the notification channel/external link; answer routing and checks. | yes (API) / no | Asking: `ask-owner`. Bot/link settings are UI: no. | header + docs |
| M17 pane-browser | Embedded WKWebView per pane, snapshot/click/type tools, frames, uploads, downloads. | yes (API) | `pane-browser-loop`. The browser needs the app; only the usage procedure is a skill. | header + control body |
| M18 secrets-and-challenge | Origin-bound secret fill, stored secret values, secret-shaped value detector, challenge detection. | yes (API) + yes (portable) | `browser-secret-fill` (API); detector rules portable: `redact-secrets`. | header + docs |
| M19 control-socket-server | Owner-only Unix socket the MCP helper talks to; verifies the caller's process tree. | no (infrastructure) | It is the API itself. Basis of API-DESIGN.md. | code (full) |
| M20 usage-limits-and-system-stats | Rate-limit windows, token burn, CPU/RAM stats, menu-bar cats and layout. | no | Native UI and sampling. | header |
| M21 ui-chrome | Settings window, welcome, file viewer, markdown renderer, fonts, pane header, permissions, update notices. | no | SwiftUI/AppKit UI. | header |
| M22 updater | Staged updates, resume nudge after restart, waiting for quiet panes. | no (API only) | App lifecycle. `app_apply_update` is in `controller-dispatch`. | header |
| M23 mcp-helper (float/mcp/main.swift) | stdio MCP server `floatterm-mcp`: 72 tools forwarded to the socket. | no (infrastructure) | Basis of API-DESIGN.md; tool list drives the skill split. | code (full) |
| M24 mem-store-and-recall | SQLite+FTS store, ranking, recall block, tiers, config, roles/scopes, live ingest, backfill, bundling, cleaning. | yes (CLI) | `memory-search` (usage of the CLI). Engine itself is code. | header + CLI help |
| M25 mem-dream | Idle session tidies its scope with a small-model subagent (prepare/apply). | no | Automatic, tied to app triggers and a subagent definition. | header |
| M26 mem-redaction-and-notes | `redact.py` secret patterns, `notes.py` secret rule and note storage. | yes (portable) | `redact-secrets` from the pattern list. | code (redact.py full) |
| M27 mem-peer-check | `peer_check.py`: personal-detail/internal-host/evasion rules for outgoing text. | yes (portable) | `outbound-text-check`. | code (head + rule list) |
| M28 mem-cli entry | `float/mem/mem` + `memcore/cli.py` command line. | yes (CLI) | Same plugin as M24. | CLI help |
| M29 remote relay scripts (float/remote) | POSIX sh and PowerShell mailbox scripts for the remote side. | yes (setup) | Part of `remote-host-setup`. | docs (REMOTE.md) |
| M30 llama build script | Builds llama-server for the memory tagger. | no | Build glue for an optional model. | header |
| M31 build-and-test scripts (float/build.sh, xctest.sh, test_summary*, float/test) | Build, sign, install, run unit tests. | yes (setup) | `floaterm-install` documents the commands; scripts stay in the repo. | docs (SETUP-FOR-AI.md, AGENTS.md) |
| M32 free-pipeline router and harness | Local router over free LLM tiers, quota status, scorecard, joblog. | yes (setup/use) | `free-llm-pipeline`. | docs (README) |
| M33 free-pipeline session and sandbox | Sandboxed Claude Code session, screen session wrapper, mailbox relay. | yes (same) | Same plugin as M32. | docs (README) |
| M34 docs/floaterm | FOR-AGENTS, USAGE, ASSISTANT, PEERS, REMOTE, SETUP-FOR-AI. | source for skills | Primary source for 12 of the plugins. | read (USAGE full; others by section) |
| M35 skills/work-weight | Existing skill: decide by two weights. | yes | `work-weight` (copied and tightened). | full |
| M36 .agents (writing-commit-messages, review-branch) | Existing commit-message skill and a Nushell branch-review command. | yes | `writing-commit-messages`, `branch-review`. | full |
| M37 examples (presets, hosts, peers, profiles, hooks, mem) | Fake example configs. | no | Data samples, referenced by skills. | listing |
| M38 macOS unit tests (macos/Tests) | 47 Float test files. | no | Not a user capability. | listing |
| M39 upstream terminal core (src/, pkg/, vendor/, include/, dist/, nix/, flatpak/, snap/, po/, example/) | Ghostty fork core in Zig/C: terminal, renderer, fonts, input, packaging. | no | Upstream terminal emulator, not FloaTerm modules. | NOT READ (counted only: 599 .zig files) |
| M40 upstream macOS UI (macos/Sources/{App,Ghostty,Features/Terminal,Splits,QuickTerminal,...}) | Ghostty's macOS app shell and terminal UI. | no | Upstream UI code. | NOT READ |

## 2. MCP tool groups (72 tools, all listed in the MCP helper, 14 groups, all read)

| Group | Tools | Skill | Scope |
|---|---|---|---|
| T1 notes (4) | note_set, note_delete, note_list, notes_all | pane-notes | pane-scoped; notes_all controller |
| T2 browser (24) | browser_open, _navigate, _snapshot, _click, _click_at, _drag, _type, _select, _scroll, _wait, _inspect, _dialog, _screenshot, _state, _back, _forward, _reload, _upload_file, _downloads, _open_external, _eval, _hide, _close, _fill_secret | pane-browser-loop, browser-secret-fill | pane-scoped |
| T3 owner-ask (2) | browser_ask_owner, browser_owner_reply | ask-owner | pane-scoped |
| T4 assistant (1) | assistant_confirm | assistant-errand-guard | pane-scoped (assistant role) |
| T5 schedule (3) | schedule_add, schedule_list, schedule_cancel | reminder-schedule | pane-scoped; target= controller |
| T6 todo-mine (3) | todo_mine_list, todo_mine_add, todo_mine_update | my-todos | pane-scoped |
| T7 todo-controller (6) | todo_add, todo_update, todo_list, todo_delete, todo_done_list, todo_restore | controller-dispatch | controller only |
| T8 controller-panes (7) | panes_list, pane_send_text, pane_open, pane_close, pane_set_role, pane_resume, sessions_restore_all | controller-dispatch | controller only |
| T9 controller-prompts (2) | pane_answer_prompt, pane_prompt_ask_owner | permission-prompt-triage | controller only |
| T10 events (1) | events_since | event-feed-reader | controller only |
| T11 update (1) | app_apply_update | controller-dispatch | controller only |
| T12 presets (5) | preset_save_session, presets_list, preset_launch, preset_create, presets_reload | session-presets | save_session pane-scoped; rest controller |
| T13 remote (4) | hosts_list, remote_send, remote_replies, remote_cdp | remote-host-setup | controller only |
| T14 peers (9) | peers_list, peer_invite, peer_join, peer_confirm, peer_remove, peer_send, peer_presets, peer_inbox, peer_reply | peer-request | controller only |

The 72 tools are the complete `tools` array of the MCP helper (counted by script). `controller only` means the app refuses the call unless the pane is the designated controller.

## 3. Plugins produced (22)

Standalone (work without the app, 10): work-weight, writing-commit-messages, branch-review, redact-secrets, outbound-text-check, remote-host-setup, floaterm-install, free-llm-pipeline, plus hybrid permission-prompt-triage and context-handoff (portable procedure, optional app automation).

Needs a running FloaTerm (API, 11): pane-notes, my-todos, pane-browser-loop, browser-secret-fill, ask-owner, reminder-schedule, controller-dispatch, event-feed-reader, assistant-errand-guard, peer-request, session-presets.

CLI (1): memory-search (needs the mem CLI and DB, not the app socket).

## 4. Not candidates, with reasons

Native UI, process control, Keychain, updater, layout, usage sampling, tagger model, dream trigger, upstream terminal: they are application behavior with no procedure a model can follow by itself.

## Appendix A. Swift file to module assignment (139 files)

- **M21 ui-chrome** (11): FloatContribute, FloatEditingWindow, FloatFileViewer, FloatFonts, FloatMarkdown, FloatPaneHeader, FloatPermissions, FloatPreNotice, FloatSettingsWindow, FloatWelcome, FloatWindowMerge
- **M11 presets-and-layout** (9): FloatLayoutRestorer, FloatLayoutSnapshot, FloatLayoutStore, FloatMenu, FloatPreset, FloatPresetLauncher, FloatPresetManagerView, FloatPresetProfileSync, FloatSessionPreset
- **M01 accounts-and-login** (23): Browser/FloatLoginBrowser, Browser/FloatPaneLogin, FloatAccountGroups, FloatAccountHome, FloatAccountSwitcher, FloatAuthHealth, FloatClaudeLogin, FloatClaudeToken, FloatClaudeTokenStore, FloatCloud, FloatCloudConnect, FloatCloudLoginRelaunch, FloatKeychainItem, FloatMagicLink, FloatManualLogin, FloatOpenShim, FloatProfiles, FloatResumePlan, FloatSessionTracker, FloatSwitchResume, FloatTokenCapture, FloatTokenPaste, FloatTrustCarryOver
- **M03 auto-compact-and-tuning** (2): FloatAutoCompact, FloatSessionTuning
- **M14 peer-messenger** (10): FloatPeerCheckOne, FloatPeerGuard, FloatPeerNet, FloatPeerPairing, FloatPeerPresets, FloatPeerProtocol, FloatPeerRules, FloatPeerService, FloatPeerSettingsView, FloatPeerTools
- **M22 updater** (3): FloatQuietRunning, FloatUpdateResume, FloatUpdater
- **M20 usage-limits-and-system-stats** (7): FloatBandLayout, FloatCats, FloatLimits, FloatResourceGuard, FloatSystemStats, FloatTokenBurn, FloatUsage
- **M15 remote-hosts** (4): FloatRemoteHosts, FloatRemoteRelay, FloatRemoteTools, FloatRemoteTunnels
- **M07 notes** (1): FloatNoteTools
- **M05 controller-and-pane-control** (7): FloatController, FloatMainStall, FloatPaneAutoClose, FloatPaneClose, FloatPaneOpen, FloatPaneRoles, FloatSubagents
- **M12 memory-engine-app-side** (9): FloatDreamAgent, FloatDreamTrigger, FloatMemory, FloatMemoryWindow, FloatTagger, FloatTaggerModel, FloatTaggerSettingsView, FloatTaggerSource, FloatTaggerTrust
- **M02 claude-process-recovery** (9): FloatAutoResume, FloatClaudeExit, FloatClaudeWatch, FloatPaneEvidence, FloatPaneResume, FloatProcessList, FloatProcessTable, FloatSessionDuplicate, FloatSessionsRestore
- **M10 event-feed-and-notifications** (3): FloatEvents, FloatNotifier, FloatTelegramAlert
- **M16 owner-bot-and-ask** (8): Browser/FloatOwnerAsk, Browser/FloatOwnerBot, Browser/FloatOwnerBotCore, Browser/FloatOwnerLink, Browser/FloatOwnerLinkCore, Browser/FloatOwnerQuestion, FloatOwnerBotSettingsView, FloatOwnerLinkSettingsView
- **M04 claude-code-bridge-and-install-glue** (5): Browser/FloatMCPRegistration, FloatClaudeBridge, FloatClaudeFlags, FloatConfigFile, FloatShell
- **M18 secrets-and-challenge** (4): Browser/FloatChallenge, Browser/FloatSecretSource, Browser/FloatStoredSecrets, FloatSecretDetector
- **M13 assistant-mode** (2): Browser/FloatAssistantTools, FloatAssistant
- **M09 schedule** (1): FloatSchedule
- **M08 todos** (5): FloatTodoDelivery, FloatTodoMineTools, FloatTodoStore, FloatTodoTools, FloatTodoWindow
- **M06 permission-prompt-answering** (3): FloatListGuard, FloatPermissionPrompt, FloatPromptAnswer
- **M17 pane-browser** (12): Browser/FloatBrowserControl, Browser/FloatBrowserEvents, Browser/FloatBrowserFrames, Browser/FloatBrowserInspect, Browser/FloatBrowserLifecycle, Browser/FloatBrowserModel, Browser/FloatBrowserStore, Browser/FloatBrowserUpload, Browser/FloatBrowserView, Browser/FloatDownloads, Browser/FloatFocusKeeper, Browser/FloatPaneWithBrowser
- **M19 control-socket-server** (1): Browser/FloatControlServer
