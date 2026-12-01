# StoreConnect MCP client templates

These files are non-secret starting points for connecting supported AI clients
to StoreConnect. They are client configurations, not MCP server
implementations. Each one holds StoreConnect's one connection address for
every store:

```text
https://mcp.storeconnect.com
```

Use the address exactly as written, with nothing after `.com`. The sign-in
page it opens asks which store to connect, so no template carries a store
address and nothing needs replacing.

| Product | Template | Destination |
|---|---|---|
| Claude Code | [`claude-code.mcp.json`](claude-code.mcp.json) | Project `.mcp.json`. Not needed with the StoreConnect package, which declares the connection |
| Codex | [`codex.config.toml`](codex.config.toml) | Merge into user or trusted-project `config.toml`. Not needed with the StoreConnect package, which declares the connection; the IDE extension loads no plugins, so use the template there |
| Gemini CLI | [`gemini.settings.json`](gemini.settings.json) | Merge into user or project `.gemini/settings.json`. Not needed with the StoreConnect package, which declares the connection |
| Google Antigravity | [`antigravity.mcp-config.json`](antigravity.mcp-config.json) | Merge into workspace `.agents/mcp_config.json`. Not needed with the StoreConnect package, which declares the connection |
| GitHub Copilot CLI | [`copilot.mcp-config.json`](copilot.mcp-config.json) | Project `.mcp.json` (preferred) or deliberate user/session scope. Not needed with the StoreConnect package, which declares the connection |
| Cursor | [`cursor.mcp.json`](cursor.mcp.json) | Project `.cursor/mcp.json`. Not needed with the StoreConnect package, which declares the connection |
| Kiro | [`kiro.mcp.json`](kiro.mcp.json) | Project or user Kiro MCP settings. Not needed with the StoreConnect package, which declares the connection |
| Grok Build | [`grok.config.toml`](grok.config.toml) | Merge into user or project `.grok/config.toml`. Not needed with the StoreConnect package, which declares the connection |
| Agentforce Vibes (experimental) | [`agentforce-vibes.mcp.json`](agentforce-vibes.mcp.json) | Merge into a Salesforce DX workspace `.mcp.json` |

## Use safely

1. Copy or merge only the `storeconnect` entry; do not overwrite other servers.
2. Use the client's native OAuth flow. On the StoreConnect sign-in page, enter
   the address of the store to work on, then sign in on that store's own page.
3. Keep credentials out of tracked files.
4. After sign-in, verify the intended store, environment, and identity with a
   read-only operation from the live server.

Antigravity requires the `serverUrl` key. Do not substitute another provider's
configuration shape. Every template contains connection details only; complete
authentication through the client's native sign-in flow. If the installed
client cannot sign in, stop and follow the current StoreConnect and client
documentation or an administrator-approved credential interface.
Credentials must never be committed.

Keep `autoApprove` empty for Agentforce Vibes. Use **Ask every time** for
initial acceptance, review each write tool request individually, and never use
**Bypass (trust all)**. This recipe currently targets the stable desktop
extension, not Agentforce Vibes IDE (formerly Code Builder).

To connect directly to one store's own address instead, follow
[Connect an AI agent to your store](https://support.storeconnect.com/article/connect-an-ai-agent-to-your-store).
See [install and verify](../../docs/mcp/install-and-verify.md) for each
product's steps.
