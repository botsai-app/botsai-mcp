---
name: botsai
description: Build, test, install and manage an AI customer-service chatbot for a business with BotsAI. Use this skill when a user asks for a chatbot, a website chat, a support or lead-collecting bot, a Telegram bot for their business, or wants to see their bot's conversations and leads.
---

# BotsAI

BotsAI builds a chatbot that answers a business's customers from the business's own website and documents. The BotsAI MCP tools do the building, so there is no chatbot code to write.

## Build a bot

1. Ask the user for the business website (or the key facts if there is none), what the bot should do (answer questions, collect leads, send people to booking, recommend products, support customers) and the owner's email.
2. Before sending the email, show the user the Terms of Use (https://botsai.app/terms.html) and Privacy Policy (https://botsai.app/privacy.html) and ask whether they agree. If they do, call `create_bot` with `accept_terms: true`. The email unlocks 100 free replies and sends the owner the website code.
3. Try the bot with `chat_with_bot`, using two or three questions a real customer would ask. If an answer is missing, add it with `add_knowledge` and try again. If an answer is outdated, `get_bot` lists the knowledge: fix it with `replace_knowledge`, or drop it with `remove_knowledge`.
4. Call `get_install_instructions` for the user's website platform and show the one line of code with the steps.

If the user is not signed in, `create_bot` returns an `edit_key`. Give it to the user, explain that it works like a password for this bot, and pass it to later tools.

## A website and leads to a CRM (signed in)

1. `create_website` makes a one-page site from what the bot knows, with its chat built in. Show the owner the texts; `update_website` changes texts, template, colors or address. It starts as a private draft.
2. Ask the owner before `publish_website`: it puts the site online for anyone to see. Paid plans include their websites; on the free plan it goes live as a demo site (banner, not on Google, no own domain) and you get an upgrade link. The owner opens and pays it themselves; never pay for them.
3. Own domain: `connect_domain` returns the DNS record(s) the owner adds where they bought the domain; `check_domain` shows when it's connected.
4. Leads to their CRM (paid plans): with the owner's OK, `add_webhook` with the CRM's inbound webhook address (GoHighLevel, a Zapier/Make/n8n hook, or their own system), then `test_webhook`. The signing secret is shown once: give it to the owner for their CRM setup.

## Manage bots

- `list_my_bots` (signed in) or `get_bot` shows a bot.
- `update_bot` changes its goals, tone, language, facts, welcome message or colors.
- `list_conversations` shows what customers asked and the leads they left.
- `connect_telegram` returns a link to the bot's page at botsai.app, where the owner enters their Telegram bot's token themselves. Never ask for tokens or keys in chat. `disconnect_telegram` stops it.
- `get_plans` lists prices. No tool pays: payment is always a link the owner opens themselves.
- These can't be undone, so confirm with the user first: `delete_bot`, `remove_knowledge`, `replace_knowledge`, `remove_webhook`, `disconnect_domain`, `disconnect_telegram`. Use `delete_bot` only when the user asks for it.

## Good practice

- Bots answer only from the business's own content. When customers ask something the content doesn't cover, add the facts with `add_knowledge`.
- The install code is for the user's own website, or a site they manage.
- Edit keys, Telegram tokens and webhook secrets are private to the owner, like passwords.
- A website's reviews come only from reviews the owner provides.
