---
name: muse-web-engine
description: >-
  Send a prompt to a web chat AI service through your own logged-in Chrome (CDP) and read the answer back, as one more backend for light LLM jobs. Use when you want a chat web app to take translation, summary or research chores from a script.
---

# Muse Web Engine

Drives a web chat AI service the way you would: open a tab of its own in a Chrome you are already logged in to, type the prompt into the chat box, wait until the answer stops changing, read it, and close the tab. No API key is involved.

**This version ships the procedure only.** The ready-made script (`scripts/muse-web.mjs`) comes in the next version. Until then, the steps and the contract below are what your own script (Playwright `connectOverCDP` or similar) should follow.

## Warning: what you send is stored
- Everything you send is stored in that service's chat history (and may feed its memory features). **Never send secrets, keys, passwords, tokens, personal data or private code.** Treat the chat as a public notebook.
- You are automating your own logged-in account. Follow that service's terms of use; stop if they forbid automation or if the account shows warnings.
- The answer is untrusted text. Do not execute commands found in it without reading them.

## Requirements
- Node 18+ and `playwright-core` (or any CDP client).
- A Chrome started with remote debugging **bound to localhost only**, with a profile folder of its own, logged in to the service by you. The automation never logs in and never reads password fields:

```sh
chrome --remote-debugging-port=<port> --remote-debugging-address=127.0.0.1 --user-data-dir=<profile-dir>
```

  Anyone who can reach that port controls the browser and its logins. Do not expose it; if Chrome runs on another machine, reach it through an ssh tunnel to localhost.

## Configuration
Keep machine-specific values out of the code; read them from the environment and stop with a clear message when one is missing. Suggested names:

| Variable | Meaning |
|---|---|
| `MUSE_CDP_URL` | CDP address of your Chrome, `http://127.0.0.1:<port>` (required, no default) |
| `MUSE_CHAT_URL` | Chat page of the service, `https://<host>/` (required). Its host tells you whether you are still logged in |
| `MUSE_USAGE_LOG` | Usage log file, one line per call: time, exit code, stage, seconds, sizes. Never the prompt or the answer |

## Procedure
1. Connect over CDP and open a **new tab**. Never touch the user's other tabs; always close your tab at the end, on success and on error.
2. Open `MUSE_CHAT_URL`. If the page ends up on another host, or shows a login form instead of the message box, stop: not logged in.
3. Find the message box by its accessible role and label (for example a textbox named "Send a message"). Read the chat log's text once as "before".
4. Click the box, insert the whole prompt as text (inserting keeps newlines without sending early), then press Enter.
5. Poll every second or so. The answer is the new log text after the last line of your prompt, minus timestamp lines. It is done when the stop/generating button is gone and the text has not changed for about 4 seconds.
6. While waiting, watch for an approval request in the page (for example the service asking to publish a file as a public link). Do not approve it automatically; stop and report it.
7. If a short answer matches the service's usage-limit message, report a usage limit instead of returning it as an answer.
8. Print the answer to stdout and one-line reasons to stderr.

Read the page through the accessibility tree and element attributes only. Do not run scripts inside the page (no `page.evaluate`): login pages share the origin, and on some setups any script evaluation there makes password filling refuse.

Prompt tips: ask for "the result verbatim" if you need exact text, since the service may shorten long output. Every call lands in the same chat thread, so keep jobs small and independent and put everything the job needs into the prompt.

## Exit codes (contract)
| Code | Meaning |
|---|---|
| 0 | answer printed |
| 1 | other error (bad arguments, missing setting, message box not found) |
| 2 | timeout (answer did not settle in time, default 300 s) |
| 3 | not logged in |
| 4 | the service says a usage limit is reached |
| 5 | the service waits for an approval; nothing is approved automatically |

## Plug it in as one backend of your light-LLM wrapper
If you have a wrapper that picks an engine per job, add the web engine as one branch, with a fallback to the next engine on any non-zero exit. Route only internal, non-sensitive text here (see `ai-task-routing` for tiers and data classes).

```sh
# inside your wrapper: $1 = instruction, stdin = body, $MUSE_CMD = your web-engine command
run_muse() { { printf '%s\n\n' "$1"; cat; } | $MUSE_CMD; }
run_muse "$instruction" < "$body_file" || run_next_engine "$instruction" < "$body_file"
```

## Status check
Before blaming the engine, open the chat page in that Chrome profile and take a screenshot or an accessibility snapshot without sending anything. A login form means the profile is not logged in: log in by hand, then retry.

## Limits
- One request at a time per Chrome profile; a round trip is typically 10 seconds or more, so this is for chores, not latency-sensitive work.
- It depends on the service's UI labels; a redesign can break it. Check the page first when it starts failing.
- On a usage limit, fall back to another engine.
