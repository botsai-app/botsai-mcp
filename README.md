# BotsAI

Build an AI chatbot for any business from its website or documents, try it, and put it on the business's website, from Claude. Signed in, BotsAI also writes the bot a website of its own, puts it on the owner's domain and sends every new lead to their CRM.

The bot answers the business's customers only from the business's own content (web pages, FAQs, price lists, spreadsheets), and says when it doesn't know. Visitors who leave a phone number or email become leads in the owner's dashboard.

**Server:** `https://botsai.app/mcp/claude` (remote, Streamable HTTP). Nothing to install, no code runs on your machine, no API key. How data, tokens and webhooks are protected: [SECURITY.md](SECURITY.md).

**Sign-in is optional.** Building a bot needs no account: each bot gets an edit key. Sign in to BotsAI (OAuth, when Claude asks) to manage all your bots without edit keys, and for websites, domains and CRM webhooks.

Guide with example prompts: https://botsai.app/build-with-ai/

## Connect

**Claude.ai / Claude Desktop:** Settings → Connectors → Add custom connector → `https://botsai.app/mcp/claude`

**Claude Code**
```bash
claude mcp add --transport http botsai https://botsai.app/mcp/claude
```

## Tools (26)

| Tool | What it does |
|---|---|
| `create_bot` | Creates a chatbot for a business. Given a website, it reads it and answers from it. Returns the bot id, edit key, website code and a link to try it. |
| `add_knowledge` | Adds a web page, text (prices, FAQ, policies) or a spreadsheet as CSV. |
| `replace_knowledge` | Replaces one knowledge source with new text or a page, or re-reads a website that changed. |
| `remove_knowledge` | Removes one knowledge source. |
| `update_bot` | Changes name, goals, tone, language, facts, welcome message, buttons or color. |
| `chat_with_bot` | Sends a test message to the bot and returns its answer. |
| `get_bot` | Shows the bot's settings, what it knows and its usage. |
| `list_my_bots` | Your bots and their usage (signed in). |
| `list_conversations` | Recent visitor conversations and the leads (phones, emails) they left. |
| `campaign_report` | Conversations and leads per ad campaign (utm tags, click ids). |
| `get_install_instructions` | The one line of code for the owner's website, with steps for WordPress, Wix, Shopify, Webflow, Squarespace, GoHighLevel or plain HTML. |
| `connect_telegram` | A link where the owner connects their Telegram bot on botsai.app themselves (no tokens in chat). |
| `disconnect_telegram` | Stops the bot answering on Telegram. |
| `create_website` | Makes a one-page website for the bot from what it knows, with its chat built in. Starts as a private draft (signed in). |
| `list_websites` / `update_website` | Lists your websites / changes a website's texts, template, colors or address. |
| `publish_website` | Puts a website online, or takes it offline. |
| `connect_domain` / `check_domain` / `disconnect_domain` | Puts a website on the owner's own domain (returns the DNS records), checks it, or takes it off. |
| `add_webhook` / `list_webhooks` / `test_webhook` / `remove_webhook` | Sends every new lead to the owner's CRM, Zapier, Make or n8n (paid plans). |
| `get_plans` | Plans and prices, with the link where the owner upgrades. |
| `delete_bot` | Deletes a bot for good, after the user confirms. |

## What the tools can do

Most tools build, test or read. These do more, and Claude should check with the user before using them:

**Send**
- `create_bot` / `update_bot` with the owner's email: email the owner their website code and dashboard link.
- `add_webhook`: from then on, sends each new lead (name, phone or email the visitor left, their question) to the web address the owner gives, such as their CRM.
- `test_webhook`: sends one sample lead, marked as a test, to that address now.
- `chat_with_bot`: sends a test message to the owner's own bot; it counts as a reply in the bot's plan.

**Publish**
- `publish_website`: puts a website online at its botsai.app address, where anyone can see it, or takes it offline.
- `update_website`: when the website is online, the change is public at once.
- `connect_domain`: makes the website answer on the owner's own domain once they add the DNS record.

**Delete** (cannot be undone)
- `delete_bot`: the bot, its knowledge, conversations and leads. It also needs `confirm: true`.
- `remove_knowledge`: one knowledge source. `replace_knowledge` removes the old source after saving the new one.
- `remove_webhook`: leads stop going to that address.
- `disconnect_domain`: the website leaves the owner's domain and stays at its botsai.app address.
- `disconnect_telegram`: the bot stops answering on Telegram (the Telegram bot itself is kept).

**Change access**
- `create_bot` returns an edit key: whoever has it can change that bot. Keep it private.
- `update_bot` with a new owner email changes who manages the bot from the BotsAI dashboard.
- `add_webhook` gives the owner's chosen address a copy of every new lead. `remove_webhook` ends it.
- `connect_domain` / `disconnect_domain` change where the website can be reached.

**Pay:** no tool pays, charges or stores payment details. When something needs a paid plan, `publish_website` or `get_plans` returns a link for the owner to open and pay themselves.

**Read from the web:** `create_bot`, `add_knowledge` and `replace_knowledge` read the public web pages the user gives. Private and internal network addresses are refused.

**WhatsApp:** this plugin has no WhatsApp tools and can't connect to or send on WhatsApp. BotsAI offers WhatsApp separately on botsai.app. If an owner has connected it there, those conversations and leads can appear in `list_conversations`, `campaign_report` and lead webhooks. Telegram uses the official Telegram Bot API.

## Try it

> "Build a chatbot for danasbakery.com that collects phone numbers for cake orders, and give me the code for WordPress."

## Plans

Free: 2 bots, 100 free replies each (once, not monthly). Paid from $29/month. See https://botsai.app/pricing/

## Links

- Website: https://botsai.app
- Terms: https://botsai.app/terms.html · Privacy: https://botsai.app/privacy.html
- Support: support@botsai.app

## License

The files in this repository are MIT licensed (see `LICENSE`). Using the BotsAI service at botsai.app is subject to its [Terms of Use](https://botsai.app/terms.html).
