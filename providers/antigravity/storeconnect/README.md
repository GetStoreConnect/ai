# StoreConnect for Google Antigravity

This package is an Antigravity plugin: StoreConnect skills and the StoreConnect
connection. Antigravity plugins load in the Antigravity App, Antigravity CLI,
Antigravity IDE, and the Antigravity IDE extensions. Installing it includes no
credentials, and nothing connects to a store until you sign in.

## Install

For Antigravity CLI, install the plugin from a checkout of the repository;
Antigravity keeps installed plugins under
`~/.gemini/config/plugins/storeconnect/`:

```shell
agy plugin install ./providers/antigravity/storeconnect
agy plugin list
```

To install it by hand, copy this directory to `.agents/plugins/storeconnect/`
at the root of a workspace, for that project only, or to
`~/.gemini/config/plugins/storeconnect/` for every workspace.

To use the skills without the plugin, install them at workspace scope so they
land in `.agents/skills/`:

```shell
npx skills add GetStoreConnect/ai -a antigravity
# Or for Antigravity CLI:
npx skills add GetStoreConnect/ai -a antigravity-cli
```

For Antigravity CLI, copy the supplied
[`AGENTS.md`](https://github.com/GetStoreConnect/ai/blob/main/templates/project-context/antigravity/AGENTS.md)
to the implementation repository root. For the Antigravity App or IDE, copy the
supplied
[`storeconnect.md`](https://github.com/GetStoreConnect/ai/blob/main/templates/project-context/antigravity/storeconnect.md)
to `.agents/rules/storeconnect.md`.

## Connect MCP

The plugin declares the StoreConnect connection in `mcp_config.json`, at
`https://mcp.storeconnect.com`, so you do not add an address. Antigravity puts
the plugin's name in front of each server it declares, so the connection
appears as `storeconnect_storeconnect`.

StoreConnect has one connection address for every store,
`https://mcp.storeconnect.com`. Its sign-in page asks which store to connect,
then opens that store's own sign-in page, where you sign in with your personal
access token from the StoreConnect Console (**Agents** > **Connect an agent**).
One connection reaches one store. To work on another store, disconnect, then
sign in again and choose the other store.

StoreConnect remote OAuth support for Antigravity is preview until it has
passed live acceptance for the target store and installed Antigravity release.

To sign in from the Antigravity App:

1. Click **Customizations** in the sidebar, then **Installed**.
2. Under **MCP Servers**, click **Authenticate** next to
   `storeconnect_storeconnect`.
3. Complete sign-in in the browser, then copy the authorization code it shows.
4. Paste the code into **Enter authorization code** and click **Submit**.

In Antigravity CLI, use `/mcp` to inspect and manage the connection, and follow
the sign-in prompt it offers. A sign-in lasts up to 12 hours; when it
expires, authenticate again the same way. If authentication is unavailable,
stop and ask the StoreConnect administrator rather than adding an undocumented
credential. Use `/skills` in Antigravity CLI to verify the plugin.

Do not also add a `storeconnect` entry to `.agents/mcp_config.json`. Because
the plugin's server carries the plugin name, the two never merge: you would have
two connections, each with its own sign-in and its own copy of every tool.

### Without the plugin

The public
[`antigravity.mcp-config.json`](https://github.com/GetStoreConnect/ai/blob/main/templates/mcp/antigravity.mcp-config.json)
template is only for using the skills without the plugin. Merge its
`storeconnect` entry into the workspace's local `.agents/mcp_config.json` and
keep the required `serverUrl` key. That entry appears as `storeconnect`.

Keep MCP permissions in **Ask** mode and approve write operations individually.
After connecting, use a read-only live operation to verify the intended store,
environment, and identity. Follow the live schemas, stage writes, preview where
available, obtain explicit approval, and recheck the result.

Credentials must never be committed. To connect directly to one store's own address instead, see
[Connect an AI agent to your store](https://support.storeconnect.com/article/connect-an-ai-agent-to-your-store).

See Google's current documentation for
[plugins](https://antigravity.google/docs/plugins),
[Agent Skills](https://antigravity.google/docs/skills), and
[MCP](https://antigravity.google/docs/mcp), plus the StoreConnect
[MCP installation guide](https://github.com/GetStoreConnect/ai/blob/main/docs/mcp/install-and-verify.md).
