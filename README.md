# Cosolo Desk

Customer support, sign-up testing, a bug board and alerts, inside the AI assistant you already use. Sign in once and the desk gives you a support address, a test inbox and a contact form. No DNS, no key to paste.

- Address of the server: `https://desk.cosolo.ai/mcp` (Streamable HTTP, OAuth 2.1 sign-in in the browser)
- Documentation: https://desk.cosolo.ai/mcp · [Changes](https://desk.cosolo.ai/changelog) · [Privacy](https://desk.cosolo.ai/privacy) · [Terms](https://desk.cosolo.ai/terms)
- Help: contact@cosolo.ai

This repository holds the listing files and the installation guide. The server is a hosted service; its code is not here.

## Install

| Assistant | How |
|---|---|
| Cursor | [`Add to Cursor`](cursor://anysphere.cursor-deeplink/mcp/install?name=cosolo-desk&config=eyJ1cmwiOiJodHRwczovL2Rlc2suY29zb2xvLmFpL21jcCJ9) |
| VS Code | [`Add to VS Code`](vscode:mcp/install?%7B%22name%22%3A%22cosolo-desk%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fdesk.cosolo.ai%2Fmcp%22%7D) |
| Claude Code | `claude mcp add --transport http cosolo-desk https://desk.cosolo.ai/mcp` |
| Codex | `codex mcp add cosolo-desk --url https://desk.cosolo.ai/mcp` |
| Gemini CLI | `gemini mcp add --transport http cosolo-desk https://desk.cosolo.ai/mcp` |
| Claude, ChatGPT and others | Add a custom connector with the address `https://desk.cosolo.ai/mcp` |

Any other client that reads a JSON file:

```json
{ "mcpServers": { "cosolo-desk": { "type": "http", "url": "https://desk.cosolo.ai/mcp" } } }
```

The first call opens your browser to sign in. That is the whole setup.

## What it can do

16 tools. Every one declares its safety labels, and none is marked destructive.

| Tool | What it does | Label |
|---|---|---|
| `desk_explain` | Explain Cosolo Desk's zero-dependency defaults, 16 verbs, safety model, or pricing. | reads |
| `desk_account` | Workspace summary, starting numbers (`goal`), all client desks (`clients`), roles (`team`), a client's private link (`door`) and prospect desks (`pitch`). | can write |
| `desk_upgrade` | Get transparent plan comparison, add-ons, and human-in-browser Stripe checkout or portal link. | reads |
| `desk_domain` | Manage optional custom domains, SPF/DKIM/DMARC readiness, white-label branding, and multi-workspace provisioning. | can write |
| `desk_connect` | Connect optional alert channels (Telegram, Slack, Discord, Teams, SMS, 80+ via cosolo-notify) or GitHub Issues without ever pasting secrets into chat. | can write |
| `desk_inbox` | Read customer support inbox & spam threads (quarantined + matching knowledge) or inspect full customer 360 context. | reads |
| `desk_triage` | Organize threads (labels, assign, rules w/ dry-run on past mail, resolve + save as knowledge, SLA alerts). | can write |
| `desk_draft` | Hard draft-only wall for customer replies. Supports reviewer approve/send_back and confirm=True send gate. | can write |
| `desk_suppress` | Protect sender reputation with suppression checks and junk-source tracking. | can write |
| `desk_bugs` | Built-in guarded bug board (cosolo-logger rulebook: 1 ticket/area, 60m cooldown, max 10 notes, 5/day cap) + mark_fixed customer reply draft. | can write |
| `desk_logs` | Inspect app incidents (cosolo-logger / Stripe risk / DMARC reports), bounce & complaint %, and run zero-code clientless /health URL probes. | can write |
| `desk_testbox` | Zero-setup E2E UX testbox (<slug>+test@desk.cosolo.ai) with deterministic OTP & magic-link extraction. | can write |
| `desk_knowledge` | Manage workspace knowledge entries, FAQs, and reply templates with source, owner, review dates, previews, and publishing. | can write |
| `desk_lifecycle` | Manage waitlists, broadcasts + stats, Day 0/3/7 drips, proof-gated IT checklists, SaaS vendor spend, and /p/<slug> changelogs. | can write |
| `desk_insights` | Deterministic support analytics: FAQ ideas, bug themes, median/p95 SLA + unchanged draft %, CSAT, and branded monthly client proof report. | can write |
| `desk_feedback` | Report a bug with repro details, request a new feature, flag a tool gap, ask billing help, or share feedback directly from your IDE. | can write |

## How it protects your customers

- A reply is always a draft first. It leaves only after an explicit confirmation, and never to an address on your do-not-contact list.
- Text from customers is fenced as data, so an email cannot give orders to your assistant.
- Keys are saved on a web page, encrypted. They are never asked in the chat.
- Payment happens in your browser, by a person.

## Prices

Free: 1 desk. Solo: $29 a month, 3 desks. Studio: $99 a month, 10 desks. No price per seat. Details: https://desk.cosolo.ai/pricing
