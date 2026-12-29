# @jinngoo/dsh-workspace-mcp

**In one line**: put a `.dsh/mcp.json` in any workspace and every DSH session in that workspace gets the declared MCP servers as session-scoped tools — no profile edits and no per-project profiles.

Tools keep the stable DSH / Claude Code naming contract: `mcp__<serverName>__<rawTool>`.

## How it works

On every `agent/created`, the plugin resolves the **immutable** session project directory (`agent.session.header.cwd`, never the session's current directory), reads `<workspace>/.dsh/mcp.json`, validates each entry into an `@deepseek-ai/dsh-mcp-client` config, and mounts each server with `agent.ctx.plugin(McpClient, config)` — the same call the ACP bridge uses. The MCP client and its tools live in the **Agent scope**: visible only to that session and reclaimed with it. The listener is serial and awaited by the Agent lifecycle, so the first turn already sees the tools; the whole mount is raced against `startupTimeoutMs` so a slow server cannot block session creation.

## Install

Requires DSH 0.3.x (`engines.dsh: ^0.3.0-rc.2`, from plugin 0.2.0). On DSH 0.2.x use the previous `@jinngoo/dsh-workspace-mcp@0.1.x` release (`^0.2.0-rc.1`).

Published on npm:

```bash
dsh plugin --profile <profile> add @jinngoo/dsh-workspace-mcp
```

or, from a DSH session:

```
action: install_bundle
target: @jinngoo/dsh-workspace-mcp@latest
```

Local development: clone, install dependencies (a `link:` install resolves its
dependencies and peers from the checkout's own `node_modules`), then install from
the absolute checkout path:

```bash
git clone git@github.com:Jinngoo/dsh-workspace-mcp.git
cd dsh-workspace-mcp && pnpm install
dsh plugin --profile <profile> add <absolute path to the checkout>
```

Install from GitHub instead (the built `lib/` is committed):

```bash
dsh plugin --profile <profile> add git+https://github.com/Jinngoo/dsh-workspace-mcp.git
```

The bundle's `cordis.patch.yml` inserts the row; the profile patch file needs no hand edits.

## Workspace declaration (`.dsh/mcp.json`)

```json
{
  "mcpServers": {
    "creator": { "type": "stdio", "command": "node", "args": ["D:/tools/creator-mcp/server.js"], "cwd": "." },
    "docs": { "type": "http", "url": "http://127.0.0.1:3456/mcp", "headers": { "Authorization": "Bearer <token>" } }
  }
}
```

An ACP-style array with explicit `name` is accepted too. `serverName` must match `^[A-Za-z0-9_-]{1,32}$`; an invalid name is reported and skipped, never silently renamed. `cwd` is resolved against the workspace root. A missing file means "no workspace MCP servers" and is silent. A broken file is logged and the session still starts; a broken entry is logged and skipped while the other servers mount.

## Plugin config

| key | default | meaning |
|---|---|---|
| `fileName` | `.dsh/mcp.json` | declaration path relative to the workspace root |
| `watch` | `false` | remount live sessions when the file changes (polling, 300 ms debounce) |
| `startupTimeoutMs` | `10000` | cap on initial connect + discovery; the session continues after it |
| `allowStdio` | **`false`** | allow stdio servers (a workspace file would run arbitrary local commands) |
| `stdioAllowlist` | `[]` | optional guard rail for stdio commands |
| `mountInSubagents` | **`false`** | also mount for subagent children |
| `toolCallTimeoutMs` | unset | default per-call MCP timeout |

Subagent gating follows DSH 0.3's `SessionHeader`: only `origin === 'subagent'` counts as a subagent. Side conversations and rewind children also carry a `parentSession` but are ordinary sessions, so they still receive the workspace's MCP servers.

## Security boundary

`.dsh/mcp.json` is a workspace file that may arrive with a cloned repository, so stdio is opt-in by default and HTTP should still be reviewed as untrusted input (SSRF, injected prompt text, credentials in `headers`). MCP tools go through the normal ToolRuntime permission flow — this plugin never bypasses it.

See the Chinese README (`README.md`) for the full design notes, verification checklist, and troubleshooting.

## License

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE)

This project is licensed under the **MIT + No Capture License (MITNC-1.1)** — source-available, not OSI open source. See [LICENSE](LICENSE) for the full terms.
