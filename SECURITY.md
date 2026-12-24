# Security and data handling

This repository holds only configuration: the MCP server address (`mcp.json`, `.mcp.json`), a skill
(`skills/botsai/SKILL.md`), the plugin manifests and a logo. **There is no code to install or
run.** Your client connects to the hosted server at `https://botsai.app/mcp/claude` over HTTPS
(Streamable HTTP). Nothing runs on your machine, and the server never asks for files or shell access.

## What the server can do

Every tool acts only on bots that belong to the caller:

- **Without signing in:** a tool needs the bot's `edit_key`, which `create_bot` returns once, to the
  person who made the bot. Without it, a tool can't read or change that bot.
- **Signed in (OAuth 2.1 with PKCE S256, one scope: `bots`):** tools reach only that account's bots,
  websites and webhooks. The person can end the app's access from their BotsAI dashboard at any time.

Tools that change things permanently carry `destructiveHint: true`, so clients ask the user first:
`delete_bot`, `remove_knowledge`, `replace_knowledge`, `disconnect_telegram`, `disconnect_domain`,
`update_bot`, `update_website`, `connect_domain` and `remove_webhook`. Every tool that sends, publishes,
deletes or changes access is listed in plain words in the README ("What the tools can do"). `delete_bot` also requires `confirm: true`.

The server **can't pay for anything**. When the website add-on needs paying, `publish_website` returns a
PayPal link for the owner to open themselves. The server can't see payment details or delete the
account.

## Data and secrets

- **Knowledge:** the pages and text the owner gives the bot. When the server reads a web page, it
  fetches public addresses only: private and internal network addresses are refused.
- **Conversations and leads:** what visitors write to the owner's bot, including any phone number or
  email they choose to leave. Only the bot's owner can read them (`list_conversations`).
- **Channel tokens:** no tool takes a Telegram token. `connect_telegram` returns a link to the bot's
  page on botsai.app, where the owner enters it themselves. Tokens are encrypted at rest, and no tool ever returns them.
- **Webhooks (paid plans, signed in):** send the owner's own new leads to the owner's own CRM or
  automation (GoHighLevel, Zapier, Make, n8n). They need HTTPS addresses, refuse private network
  addresses, and every delivery is signed (`BotsAI-Signature`, HMAC-SHA256). The signing secret is
  shown once and stored encrypted.

Privacy policy: https://botsai.app/privacy.html · Terms: https://botsai.app/terms.html

## Reporting a vulnerability

Email support@botsai.app with "Security" in the subject. Please don't open a public issue.
