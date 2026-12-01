# StoreConnect for GitHub Copilot CLI

This package provides StoreConnect skills and specialist agents for GitHub
Copilot CLI, and declares the StoreConnect connection. Installing it includes
no credentials, and nothing connects to a store until you sign in.

## Install

```shell
copilot plugin marketplace add GetStoreConnect/ai
copilot plugin install storeconnect@storeconnect-ai
copilot plugin list
```

For a local checkout:

```shell
copilot plugin install ./providers/copilot/storeconnect
```

Reinstall a local-path plugin after changing its checkout. In an interactive
session, use `/agent` and `/skills list` to verify that both component types
loaded.

## Connect MCP

The plugin declares the StoreConnect connection, `storeconnect`, at
`https://mcp.storeconnect.com`, so you do not add an address.

StoreConnect has one connection address for every store,
`https://mcp.storeconnect.com`. Its sign-in page asks which store to connect,
then opens that store's own sign-in page, where you sign in with your personal
access token from the StoreConnect Console (**Agents** > **Connect an agent**).
One connection reaches one store. To work on another store, disconnect, then
sign in again and choose the other store.

In an interactive session, run `/mcp` to see the connection. When it reports
that authentication is needed, run `/mcp auth storeconnect` and complete
sign-in in the browser. A sign-in lasts up to 12 hours; when the connection
shows `needs-auth` again, rerun `/mcp auth storeconnect`.

The declaration lists `"tools": ["*"]` explicitly (the default full live
tool selection) so the choice stays visible in review; this selects tools and
does not auto-approve calls. Keep the normal per-call approvals enabled.

In Copilot CLI, the plugin's server replaces a `storeconnect` entry you added
yourself, because a plugin's definition takes precedence over an installed
server with the same name. In VS Code, a plugin's servers appear alongside your
own, so a `storeconnect` entry you added there is a second connection with its
own sign-in; remove it. Copilot cloud agent and Copilot code review do not
support remote servers that sign in with OAuth, so they cannot use this
connection.

If Copilot cannot complete native sign-in, stop and follow the current
StoreConnect and Copilot documentation or an administrator-approved credential
interface.

### Without the plugin

The public
[`copilot.mcp-config.json`](https://github.com/GetStoreConnect/ai/blob/main/templates/mcp/copilot.mcp-config.json)
template is only for using the skills without the plugin. For implementation
repositories, base a project `.mcp.json` on it; it already holds the address.
Trust the intended workspace, then inspect the source and resolved server
before its first operation:

```shell
copilot mcp list --json
copilot mcp get storeconnect --json
```

Use a concrete allowlist in place of `"tools": ["*"]` when the required live
tool names are known.

For a deliberately user-global connection, use:

```shell
copilot mcp add storeconnect --type http \
  --url https://mcp.storeconnect.com --tools "*"
```

For one session, pass an otherwise untracked config with
`copilot --additional-mcp-config @/absolute/path/storeconnect.mcp.json`.

To connect directly to one store's own address instead, see
[Connect an AI agent to your store](https://support.storeconnect.com/article/connect-an-ai-agent-to-your-store).

After connecting, use a read-only live operation to verify the intended store,
environment, and identity. Follow the live schemas, stage writes, preview where
available, obtain explicit approval, and recheck the result.

See the full [MCP installation guide](https://github.com/GetStoreConnect/ai/blob/main/docs/mcp/install-and-verify.md).
Credentials must never be committed. Use
`copilot plugin update storeconnect` for marketplace updates and
`copilot plugin uninstall storeconnect` when removing the optional package.
