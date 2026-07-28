---
name: create-telegram-bot
description: Create, inspect, edit, check, list, or publish BotNest Telegram bots from a plain-language request, including arbitrary custom block graphs and stateful behavior. Use whenever the user asks to make or change a Telegram bot, describes desired Telegram bot behavior, asks about BotNest bots, or wants to publish a prepared BotNest bot.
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
6. Call `get_flow_builder_context` without a `bot_id`. Design a complete flow
   from the returned `flow_format`, `block_catalog`, constraints, and reaction
   catalog. Do not invent block kinds or fields.
7. Call `prepare_telegram_bot` with the complete goal, stable key, and complete
   flow. The host model designs the graph; BotNest validates and stores it, so
   custom generation does not depend on a separate BotNest LLM subscription.
   If validation fails, repair every returned detail and retry with the same
   key. Never remove a requirement merely to make validation pass.
8. Present the suggested name and a compact summary of the proposed behavior.
   Give the returned `telegram_creation_url` as the primary next action and ask
   the user to open it and confirm the creation in Telegram.
9. Never ask the user to paste a Telegram bot token. Never display, request, or
   infer bot tokens, OAuth credentials, or other secrets.
10. Do not claim that the bot is ready just because preparation succeeded.
   After the user confirms in Telegram, call `get_bot_creation_status` with the
   returned `setup_id`.
11. If the status is `pending`, `telegram_linked`, or `provisioning`, say what
   is still happening and check again when the user asks or confirms the
   Telegram step is complete.
12. When the status is `ready`, show the bot username and Telegram URL. Briefly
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
2. Call `get_flow_builder_context` with that `bot_id`. Use `current_flow` as
   the starting point and the returned catalog as the only supported block
   contract.
3. Treat the user's edit request as the complete desired behavior after the
   update. Preserve every requirement, including ordering, state scope, tone,
   and success criteria. Preserve unrelated current behavior unless the user
   explicitly replaces it.
4. Design the complete resulting flow and call `update_telegram_bot` with the
   resolved `bot_id`, complete goal, and complete flow. An explicit user request
   to change that bot is sufficient confirmation. If validation fails, repair
   the graph from the returned details and retry.
5. The update keeps the same Telegram bot and creates a recoverable flow
   snapshot before replacing its behavior. Do not create a replacement bot
   unless the user explicitly asks for one.
6. After success, return the existing username and Telegram URL, summarize the
   new behavior, and give a concrete test action.

## Reactions and stateful sequences

- Use only values returned in `telegram_reaction_emojis`. Telegram supports one
  standard reaction per message, while BotNest can choose that reaction from a
  stateful sequence.
- For a strict cycle, create an output block with `mode: react`,
  `reply_to_message_id: ${message.message_id}`, a valid `reaction_emoji`
  fallback, and `reaction_sequence` containing 2–20 reactions in the exact
  requested order. The cursor is independent per chat.
- Sequences are not limited to two reactions. Never discard an emoji, shorten
  an order, substitute a reaction, or claim a limit unless the current builder
  context explicitly establishes it.

## Integrity rule

Never silently apply a partial interpretation. If the complete requested
behavior cannot be represented by the current block catalog, do not mutate the
bot. Explain the exact unsupported requirement and keep the existing bot
unchanged. Do not revert to an older behavior unless the user explicitly asks.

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
