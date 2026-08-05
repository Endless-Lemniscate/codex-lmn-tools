# Codex LMN Tools

A Codex marketplace for LMN-flavored infrastructure, operations, and security tools.

The marketplace exposes `security-auditor@codex-lmn-tools`.

The botnest plugin has moved to its own public repository and marketplace:
<https://github.com/botnest-app/botnest-plugin>.

## Install

```bash
codex plugin marketplace add Endless-Lemniscate/codex-lmn-tools --ref main
codex plugin add security-auditor@codex-lmn-tools
```

Restart the ChatGPT desktop app and start a new Codex task after installation.

To install botnest from its production marketplace instead:

```bash
codex plugin marketplace add botnest-app/botnest-plugin --ref main
codex plugin add botnest@botnest
```

## Codex config

Public marketplace source:

```toml
[marketplaces.codex-lmn-tools]
source_type = "git"
source = "https://github.com/Endless-Lemniscate/codex-lmn-tools.git"

[plugins."security-auditor@codex-lmn-tools"]
enabled = true

```

For local development, point `source` at this checkout and use `source_type = "local"`.
