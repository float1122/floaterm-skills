# Core slimming design: modules installed from the GitHub marketplace

Decision (owner): the skills repo is public, and the core is emptied so modules are installed from GitHub through the Claude Code plugin marketplace. Design only. No app code, no remote, no push.

## 0. What can and cannot leave the core

A marketplace plugin is files that Claude Code loads: skills (markdown), commands, hooks, MCP server config, scripts. It is **not** a way to ship compiled Swift into the signed app bundle, and the app has no plugin loader. So "empty the core" has three layers with different answers:

| Layer | Examples | Can leave core via marketplace? |
|---|---|---|
| A. Procedure and guidance | skills, command prompts, agent docs, usage guides, setup guides | Yes, fully. This is what the 22 plugins in this repo are. |
| B. Out-of-process helpers | memory CLI (Python), free-pipeline scripts, remote relay scripts, tagger build script | Yes, as plugins that ship scripts, with a bundled fallback (section 4). |
| C. In-app compiled code | terminal, control socket, MCP helper, browser, controller, notes, to-dos, schedule, guards | No. Stays, by design (section 1). |

Honest consequence: the Swift app does not become "empty"; the repository around it does. The payoff is that guidance, setup procedures and optional engines ship and update independently of app releases.

## 1. Stay in core vs leave

### Stays in core (minimal core)
| Module | Why it must stay |
|---|---|
| Upstream terminal and macOS UI (M39, M40) | The product itself. |
| Control socket + MCP helper (M19, M23) | Every skill talks to the app through them; the tool descriptions and MCP `instructions` stay here so the tools are usable with zero plugins installed. |
| Pane browser, secret fill, challenge detection (M17, M18) | Needs the WebView; secret handling must be enforced in code. |
| Controller, pane control, process recovery, events (M02, M05, M10) | Process table and pane lifecycle. |
| Notes, to-dos, schedule (M07, M08, M09) | State stores that survive restarts. |
| Guards in code: permission-prompt refusal list, assistant click guard, secret detector, peer checks (M06, M13, M14, secret part of M18) | Policy: enforceable in code stays in code. A plugin must never be the only thing between the model and a risky action. |
| Peer messenger networking and crypto (M14) | Security-critical Swift. |
| Accounts, updater, layout, settings UI, usage UI (M01, M04, M11 layout, M20, M21, M22) | Native or keychain-bound. |
| Memory feeding, dream trigger, tagger wiring (M12) | App wiring; the CLI itself is layer B. |

### Leaves core (installed from the marketplace)
| Item | Today | After | Plugin |
|---|---|---|---|
| Generic skills (work weight, commit style, branch review) | `skills/`, `.agents/` in the repo, manual symlink | marketplace | work-weight, writing-commit-messages, branch-review |
| Safety procedures | docs | marketplace | redact-secrets, outbound-text-check, permission-prompt-triage |
| Tool usage procedures | docs/floaterm (USAGE, FOR-AGENTS, ASSISTANT, PEERS) | marketplace | pane-notes, my-todos, pane-browser-loop, browser-secret-fill, ask-owner, reminder-schedule, controller-dispatch, event-feed-reader, assistant-errand-guard, peer-request, session-presets, context-handoff |
| Setup procedures | SETUP-FOR-AI, REMOTE | marketplace | floaterm-install, remote-host-setup |
| Free pipeline (scripts, config) | `free-pipeline/` in repo | marketplace (phase 2, scripts) | free-llm-pipeline now documents it; a later plugin ships the scripts |
| Remote relay scripts | `float/remote/` | marketplace (phase 2) | ships next to remote-host-setup |
| Memory CLI usage | docs | marketplace | memory-search (usage only; engine stays, see 4.4) |
| Future: daily book module | not present | marketplace | `book-daily` (slot reserved, see README) |

## 2. Install and update flow

### 2.1 First install (per user)
1. The app never installs anything silently. Settings gets a "Skills" section (and the welcome window one line) offering the recommended set. One click runs, in a login shell exactly like `FloatMCPRegistration` does today:
   `claude plugin marketplace add OWNER/REPO` then `claude plugin install <name>@floaterm-skills` for each chosen plugin.
2. **Per login profile.** Each profile has its own `CLAUDE_CONFIG_DIR`, and plugins install per config directory. The install loop must run once per profile (same pattern and same per-profile result report as the MCP registration). A profile that logs in later is caught by the same "toggle on again" path used for MCP.
3. A human can do the same by hand with the two commands in README. The app only automates them.
4. Inside a Claude Code session the equivalent is `/plugin marketplace add OWNER/REPO` and `/plugin install <name>@floaterm-skills`.

### 2.2 Version pinning
- **Marketplace pin.** The app's recommended-set file carries a reviewed commit SHA for the marketplace repo and registers the marketplace with `ref` = that SHA (the docs call this out: a full commit SHA as `ref`; needs Claude Code 2.1.324 or newer; older versions cannot load a marketplace pinned this way). Relative-path plugins inherit the marketplace commit, so one SHA pins all 22 plugins.
- **Plugin versions.** Each plugin's `plugin.json` carries `version` (all start at 0.1.0). Bump it on every change, because installed copies are cached and only update when the version changes.
- **Compatibility.** Entries may set `engines.claude-code` (Claude Code version range). The minimum FloaTerm version a plugin needs goes into the entry's free-form `metadata` (Claude Code ignores it, the app reads it). A plugin that needs a tool the running app lacks is not offered.
- **Recommended-set file** (bundled in the app, design): list of `{name, minVersion, marketplaceSha}`. The app compares it with `claude plugin list` and shows "update available" or "up to date". Moving the pinned SHA is a release step done after review of the diff, never automatic.
- **Moving fast vs safe.** Track the default branch only for an opt-in "latest" switch; the recommended set is always pinned.

### 2.3 Updates
- Updates are a human action in the Skills section, or Claude Code's own marketplace update. No background network call from the app itself.
- Removal: removing a plugin from the marketplace does not uninstall it on user machines unless `forceRemoveDeletedPlugins` is true. Leave it false. Renames go in `renames`.
- Rollback: re-pin to the previous SHA in the recommended-set file and reinstall; installed caches keep working meanwhile.

## 3. Rule: nothing existing may break

1. **Tools do not depend on plugins.** Every MCP tool, its description and the MCP `instructions` text stay in the app. A pane with zero plugins installed behaves exactly as today. Plugins only add procedure on top.
2. **Guards stay in code** (section 1). Plugin absence, a stale plugin, or a malicious plugin cannot weaken a guard.
3. **Phase gating.** Nothing is deleted from the app or repository in the same release that introduces the marketplace. Bundled copies stay for two releases (N, N+1) and are removed at N+2 only for layer A items, and only after the checks in section 5 pass.
4. **All plugin checks are asynchronous and cached.** App launch, pane start and every tool call never wait for the network or for `claude plugin`. Failure shows one quiet status line in Settings, not a dialog.
5. **No removal by the app.** The app may propose cleanup (for example an old manual skill symlink) and show the command; it never deletes anything itself.

## 4. Behavior per module: before install, failure, offline, GitHub down

Failure modes covered: (a) not installed yet, (b) install command fails (no `claude` CLI, Claude Code too old for plugins or for SHA pinning, login missing), (c) offline, (d) GitHub unreachable, rate limited, repo moved or deleted, (e) marketplace name or plugin missing or renamed, (f) bad or tampered content.

| Module | (a) Before install | (b) Install fails | (c)(d) Offline / GitHub down | Fallback |
|---|---|---|---|---|
| Generic skills (work-weight, commit style, branch review) | Not available. They were never wired into the app (manual symlink before), so nothing regresses. | Status line "not installed", retry button. | Already-installed copies keep working from the plugin cache; first install must wait for the network. | The repo's `skills/` and `.agents/` stay for N and N+1, so the old manual symlink route still works. |
| Safety procedures (redact-secrets, outbound-text-check, permission-prompt-triage) | The in-app guards still apply; the skills are an extra layer for text the model handles itself. | Same. | Cached copies work. | Guards in code are the real fallback and never move. |
| Tool usage procedures (12 plugins) | Tools work; the model uses the tool descriptions and the MCP `instructions`. Less guided, not broken. | Same. | Cached copies work. | Tool descriptions and `instructions` stay in core. Docs stay bundled for N and N+1. |
| Setup procedures (floaterm-install, remote-host-setup) | Docs in the repo and the welcome window link still exist. | Same. | Procedure text is also in the docs folder until N+2. | Repo docs. |
| Free pipeline | Optional feature. Not installed means the Settings item says "not installed" and shows the install line. Existing users keep their local checkout. | Existing checkout keeps working. | Existing checkout and its local router do not need GitHub. | Path precedence: use an existing local `free-pipeline` checkout first, plugin copy second. |
| Remote relay scripts | The remote machine already has its copy of the script; the app never runs it locally. | No effect on already-deployed relays. | Same. | Script stays in the repo until N+2; the remote keeps its copy. |
| Memory CLI | **Do not move the engine.** Hooks and the app call it on every session start and turn; a failed install would break memory. The engine stays bundled in the app (layer C-adjacent). Only usage guidance (memory-search) moves. | No effect. | No effect. | Bundled CLI. If a later phase ever ships a newer CLI by plugin, the app must prefer it only when its version is at least the bundled one and a checksum matches; otherwise silently use the bundled one. |
| Daily book module (future) | Absent; nothing depends on it. | Status line only. | Cached copy keeps working. | None needed; additive. |

(e) Plugin or marketplace missing or renamed: installing by a stale name reports "not found"; the recommended-set file is the single place the names live, so a rename ships as one file change plus a `renames` entry in the marketplace. The app treats "not found" like "not installed".

(f) Tampered or compromised content: a public repo that feeds instructions into every user's Claude is a supply-chain surface. Mitigations: pinned SHA only for the recommended set; the release step is a reviewed diff of all SKILL.md changes; plugins that ship scripts or hooks (phase 2) get a stricter review than markdown; a skill can never grant what the in-app guards refuse; the human sees what is installed in the Skills section. Do not enable auto-update of the marketplace for the recommended set.

## 5. Migration for current users

1. **Release N (additive).** Ship the Skills section, recommended-set file and install helper. Existing behavior unchanged. The repo gains this marketplace. Nothing bundled is removed.
2. **Detection.** On launch (async, cached) the app runs `claude plugin list` per profile and records which recommended plugins are present. No network.
3. **Existing manual skills.** Users who symlinked `work-weight` into their skills directory will see two entries after installing the plugin (the plain one and the plugin-prefixed one). The app shows the one-line command to remove the old symlink and leaves it to the human.
4. **Existing users of free pipeline or remote relay.** Detected by presence of their config (`hosts.json`, local free-pipeline checkout). They keep working untouched; the plugin is offered, not required.
5. **Release N+1.** Surface the Skills section more prominently (welcome window line). Still nothing removed.
6. **Release N+2 (slim).** Remove bundled layer A copies (docs duplicated as skills, `skills/`, `.agents/` skills) only if: the install helper has shipped for two releases, the repo docs remain as plain reading material, and the tool descriptions in core are intact. Layer B scripts are removed only after their plugin versions have shipped a release with the bundled-fallback logic from section 4. If any check fails, N+2 ships without the removal.
7. **Rollback.** A release can restore bundled copies from git history; installed plugins stay usable because they live in Claude Code's cache, not in the app.

## 6. Test plan (to run when implemented)

- Fresh Mac, no `claude` CLI: Settings shows "not installed", app and all tools work.
- Plugins installed, network off: skills load from cache, no dialogs.
- Marketplace pinned to an old SHA: install succeeds; recommended-set drift shows "update available".
- Claude Code older than the pin requirement: install reports the version message; status line only.
- Rename a plugin in the marketplace: stale name reports not found; the app shows "not installed".
- Two profiles: install runs per profile; one failing does not block the other.
- Disable every plugin: run the existing unit suite and one pane session end to end; nothing differs from today.

## 7. Open points for the owner (not blocking)

- Repository location (`OWNER/REPO`) and marketplace name: `floaterm-skills` is used as a working name; it is not a reserved name.
- Whether layer B (free pipeline, relay scripts) should move in phase 2 or stay in the main repo.
- Memory CLI: this design keeps the engine bundled. Moving it out is possible but trades startup safety for little gain.
