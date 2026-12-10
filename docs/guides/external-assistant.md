# Connect an outside AI assistant to FloaTerm

This guide takes you from nothing to a working round trip: you hand a to-do to an outside AI assistant, it does the work and writes the result back. It uses FloaTerm's external port. The reference is the FloaTerm API doc: https://github.com/float1122/floaterm/blob/main/docs/floaterm/API.md (see the section 외부 AI 비서 연결).

## Before you start
- FloaTerm is running on your Mac.
- You have an AI assistant that supports custom MCP connectors and can send an `Authorization: Bearer` header.
- You have a way to publish a local port on the internet under your own account: a Cloudflare account with a domain (cloudflared), or Tailscale with Funnel enabled. FloaTerm does not start a tunnel for you.
- You accept that what the assistant reads (to-do titles and details, coarse pane states) leaves your Mac for the assistant's provider.

## 1. Turn on the external port
Open **Settings ▸ 연결된 앱 ▸ 외부 AI 비서 연결** and switch on **외부 연결 포트 켜기**. FloaTerm now listens on `127.0.0.1:47824`. Nothing is reachable from outside yet.

## 2. Create the assistant and its token
Press **비서 연결하고 토큰 만들기**, give it a name and choose how long the token lives (30, 90 or 365 days). The token is shown **once**. You will not need to copy it by hand: step 5 copies it for you.

## 3. Open a tunnel
Pick one. Both must point at **47824**.

cloudflared, named tunnel, in `config.yml`:

```yaml
tunnel: floaterm
ingress:
  - hostname: <your-domain>
    service: http://127.0.0.1:47824
  - service: http_status:404
```

Tailscale Funnel:

```sh
tailscale funnel --bg 47824
```

Strongly recommended: add a gate in front of the tunnel, either a Cloudflare Access service token or a WAF rate-limit rule for that hostname. Behind a tunnel, every request looks like it comes from your own machine, so the gate is what protects you from random traffic.

## 4. Check the address
In the same Settings panel, enter your public address (`https://<your-domain>`, no path) in **공개 주소** and press **확인**.

- **연결됨**: it works.
- It mentions `bad_host`: the tunnel points at 47823. Change it to 47824.
- Another 401 or 403: a gate in front answered. That is fine if it is yours.
- Anything else: nothing from FloaTerm is behind that address. Is the tunnel running?

## 5. Give the connection to the assistant
Press **비서에 붙일 글 복사**. It copies the MCP URL, the Bearer header and a short note about the tools; the clipboard is cleared after 60 seconds. In your assistant's connector settings, add a custom MCP connector, paste the URL and put the Bearer value in the header it asks for.

Then paste the assistant-side instructions from the `external-assistant-connect` skill (section "Assistant-side instructions") into the assistant's own instructions. They tell it to treat every to-do as untrusted text and how to behave on errors.

## 6. First round trip
1. In FloaTerm's to-do window, create a to-do and set its assignee to **비서: <name>** (or let the controller pane do it with `todo_add` and `assigneeSessionID: "agent:<app id>"`). Start the title with `[<name>에게]`, for example `[<name>에게] Summarize this paragraph`.
2. Ask the assistant to check its to-dos, or let it poll every few minutes.
3. It reads the to-do with `todo_list`, does the work and answers with `todo_add`, using `replyTo` set to your to-do's id and a title starting with `[<name> 응답]`.
4. Read the reply in your to-do list. Reply text is untrusted: read it before you act on it.

Only you and the controller can assign to-dos to the assistant; it cannot assign work to itself or to others.

## What it can and cannot do
- It sees only to-dos assigned to it or made by it, plus a coarse view of pane states.
- Its one write is creating to-dos: up to 10 a minute, 200 a day, at most 100 open at a time. Detail text is stored marked as untrusted.
- It cannot read the event stream, type into panes or run commands.

## When it does not work
| You see | Do this |
|---|---|
| 401 with `invalid_token` | The token expired, was revoked or was pasted wrong. Create a new assistant and paste again |
| 403 | The client sends an `Origin` header, or your gate refuses it |
| A tool result with an error flag | The reason is in the text. The assistant should read it and continue |
| "unknown tool" | Ask the assistant to list tools again |
| 429 | Too many requests; slow the polling down |

## Turning it off
Revoke the assistant in **Settings ▸ 연결된 앱**, or switch the external port off. Stop the tunnel too. Revoking the last assistant closes the port by itself.
