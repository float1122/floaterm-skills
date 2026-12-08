---
name: floaterm-install
description: >-
  Build and install FloaTerm from source on a Mac, one verified step at a time. Use when asked to install, build, update or set up FloaTerm.
---

# FloaTerm Install

Step by step, run each check and continue only when it passes. Do not invent commands that are not in the repo.

## Rules
1. Secrets are typed by the human, never by you. Never `cat` a secret file or paste one into chat.
2. macOS permission dialogs, Keychain prompts, Claude Code login and `sudo` are the human's. Tell them what will appear and wait.
3. Show the human the DISCLAIMER file before starting.
4. Never commit the data folder `~/Library/Application Support/FloatTerm/` or anything under `~/.config/`.

## Steps
1. **Check the Mac:** Apple silicon, Xcode 26, Zig 0.16.0, Python 3, CMake, at least 15 GB free (`uname -m`, `xcodebuild -version`, `df -h ~`). The build looks for zig at `~/.local/zig/zig-aarch64-macos-0.16.0/zig`; a zig only on PATH is not used, so set `ZIG=/path/to/zig` if it lives elsewhere.
2. **Get the source:** `git clone https://github.com/float1122/floaterm ~/floaterm`.
3. **Build:** `float/build.sh` (add `--test` to run tests first). Tests only: `float/xctest.sh`, never a bare `xcodebuild test`. The build stops when the disk has under 15 GB free or memory pressure is critical: ask the human before rerunning with `FLOAT_FORCE_BUILD=1`.
4. **Install (ask first):** `float/build.sh --install` **deletes the existing `/Applications/FloatTerm.app` and replaces it**. If FloaTerm is running (or the build runs inside one of its panes), it only stages the update in `~/Library/Application Support/FloatTerm/update` and the swap happens on the next relaunch, which stops every pane. Tell the human this and wait for a yes before using `--install`.
5. **First launch:** the human opens the app; check `pgrep -fl FloatTerm.app`.
6. **Claude Code integration:** the human turns on Settings > Usage > Claude Code integration. Verify `claude mcp list | grep floatterm-browser`; inside a pane the tools appear as `mcp__floatterm-browser__<name>`.
7. **Profiles and presets (optional):** profiles in Settings > Accounts, logins are the human's job; presets in `examples/presets.json`.
8. **Controller pane (optional):** pane menu > designate as controller.
9. **Notification channel (optional):** the human connects it in Settings. Never ask for, paste or log its token.

## If stuck
Missing Xcode/Zig/CMake: the human installs them. Slow build: lower `FLOAT_JOBS`. Signing: the build signs with the first Apple Development or Developer ID identity it finds; set `FLOATTERM_SIGN_IDENTITY` to pick one. Unsigned build: macOS privacy grants reset on every rebuild, tell the human.
