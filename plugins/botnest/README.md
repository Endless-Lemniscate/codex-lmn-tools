# BotNest Plugin

Installable Codex package for the stage BotNest MCP server.

The plugin combines:

- a workflow skill for creating and editing arbitrary validated bot flows from
  a plain-language request;
- a bundled local MCP bridge to `https://stage.botnest.app/mcp`;
- Telegram-only OAuth device authorization with no localhost callback;
- safe builder-context, status, list, full-flow update, and explicit publish
  actions.
- provider-aware LLM preflight that selects a compatible credential/model and
  exposes a direct OpenRouter authorization action instead of asking for keys;
- reliable conversational defaults, with free/experimental models presented as
  an explicit trade-off rather than silently selected;
- live Telegram profile editing for names, descriptions, commands, menu
  buttons, localizations, suggested administrator rights, and avatars;
- a bounded local image hand-off so Codex can generate an avatar and install
  it without exposing arbitrary local files or asking for a bot token.
- one concise optional profile-polish step with three name/description/avatar
  directions after a new bot is ready.

The bridge stores OAuth credentials in the plugin's private `PLUGIN_DATA`
directory and refreshes them automatically. It requires Python 3.10 or newer.

## Install from Codex LMN Tools

```bash
codex plugin marketplace add Endless-Lemniscate/codex-lmn-tools --ref main
codex plugin add botnest@codex-lmn-tools
```

Restart the ChatGPT desktop app, enable BotNest in **Plugins**, and start a new
conversation. The marketplace is public, so installation does not require
access to the private BotNest application repository. The same ChatGPT account
does not synchronize personal local marketplaces between machines.
