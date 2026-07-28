---
name: create-telegram-bot
description: Create, check, list, or publish BotNest Telegram bots from a plain-language request. Use whenever the user asks to make a Telegram bot, describes desired Telegram bot behavior, asks about BotNest bots, or wants to publish a prepared BotNest bot.
---

# Create a Telegram bot with BotNest

Turn the user's description into a working BotNest-managed Telegram bot with
as little friction as possible.

## Creating a bot

1. If a BotNest tool returns `authorization_required`, show its HTTPS
   `authorization_url` as a clickable primary action. Tell the user to confirm
   with Telegram and return to Codex. Never ask them to copy or paste a
   localhost callback, authorization code, device code, password, API key, or
   Telegram bot token.
2. When the user continues after Telegram confirmation, retry the original
   BotNest tool with the same arguments. The local bridge exchanges and stores
   the OAuth session automatically. If authorization is still pending, keep
   showing the same HTTPS URL; do not start a duplicate flow.
3. Treat the user's original description as the source of truth. Preserve all
   requested behavior, questions, tone, data to collect, and success criteria.
4. Ask a follow-up only when the request does not contain enough information to
   infer a useful bot. If a reasonable first version can be made, proceed
   immediately and explain that it can be refined later.
5. Create one stable `idempotency_key` for this creation attempt and keep using
   that exact value for every retry in the conversation.
6. Call `prepare_telegram_bot` with the complete goal and the stable key.
7. Present the suggested name and a compact summary of the proposed behavior.
   Give the returned `telegram_creation_url` as the primary next action and ask
   the user to open it and confirm the creation in Telegram.
8. Never ask the user to paste a Telegram bot token. Never display, request, or
   infer bot tokens, OAuth credentials, or other secrets.
9. Do not claim that the bot is ready just because preparation succeeded.
   After the user confirms in Telegram, call `get_bot_creation_status` with the
   returned `setup_id`.
10. If the status is `pending`, `telegram_linked`, or `provisioning`, say what
   is still happening and check again when the user asks or confirms the
   Telegram step is complete.
11. When the status is `ready`, show the bot username and Telegram URL. Briefly
   explain what the generated bot does.

## Publishing

Creation and publication are separate actions. Do not call
`publish_telegram_bot` unless the user explicitly asks to publish the ready bot
or clearly confirms a publication proposal. Before calling it, state that the
bot will become publicly accessible in Telegram. After success, return the
public Telegram URL.

## Editing an existing bot

1. Use `list_bots` to resolve a referenced name, username, “last bot”, or other
   natural-language reference to an owned `bot_id`.
2. Treat the user's edit request as the complete desired behavior after the
   update. Preserve every requirement, including ordering, state scope, tone,
   and success criteria.
3. Call `update_telegram_bot` with the resolved `bot_id` and complete goal. An
   explicit user request to change that bot is sufficient confirmation.
4. The update keeps the same Telegram bot and creates a recoverable flow
   snapshot before replacing its behavior. Do not create a replacement bot
   unless the user explicitly asks for one.
5. After success, return the existing username and Telegram URL, summarize the
   new behavior, and give a concrete test action.

## Existing bots and errors

- Use `list_bots` when the user asks what bots they have or when a bot ID must
  be resolved before publication.
- If BotNest requests authentication, tell the user to connect through the
  returned stage HTTPS Telegram authorization screen. Do not invoke native
  loopback OAuth or suggest Google login, passwords, API keys, callback
  copying, or manual token entry.
- Translate tool error codes into a short useful explanation. Preserve privacy:
  a missing or foreign setup is simply “not found”.
- If creation is temporarily unavailable, keep the user's full description in
  the conversation so the operation can be retried with the same
  `idempotency_key`.
