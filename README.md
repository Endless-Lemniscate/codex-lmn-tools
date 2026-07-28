# Codex LMN Tools

A Codex marketplace for LMN-flavored infrastructure, operations, and security tools.

The marketplace exposes:

- `security-auditor@codex-lmn-tools`
- `botnest@codex-lmn-tools`

Both plugins are bundled under `plugins/`, so Codex can read their manifests,
skills, scripts, and interface metadata directly from the marketplace checkout.

## Install

```bash
codex plugin marketplace add Endless-Lemniscate/codex-lmn-tools --ref main
codex plugin add botnest@codex-lmn-tools
```

Restart the ChatGPT desktop app and start a new Codex task after installation.
BotNest uses callback-free Telegram authorization against
`https://stage.botnest.app`; it does not require Google login or a localhost
OAuth callback.

## Codex config

Public marketplace source:

```toml
[marketplaces.codex-lmn-tools]
source_type = "git"
source = "https://github.com/Endless-Lemniscate/codex-lmn-tools.git"

[plugins."security-auditor@codex-lmn-tools"]
enabled = true

[plugins."botnest@codex-lmn-tools"]
enabled = true
```

For local development, point `source` at this checkout and use `source_type = "local"`.
