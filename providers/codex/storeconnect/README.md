# StoreConnect for Codex

This package provides StoreConnect skills for Codex CLI and for Codex in the
ChatGPT desktop app, and declares the StoreConnect connection. Installing it
includes no credentials, and nothing connects to a store until you sign in.
Start a new session after installing the plugin so Codex discovers its skills.

The Codex IDE extension does not load plugins. In the IDE extension, use the
portable root `skills/` catalog and the manual connection described below.

## Install

```shell
codex plugin marketplace add GetStoreConnect/ai --ref main
codex plugin add storeconnect@storeconnect-ai
codex plugin list
```

## Connect MCP

The plugin declares the StoreConnect connection, `storeconnect`, at
`https://mcp.storeconnect.com`, so you do not add an address.

StoreConnect has one connection address for every store,
`https://mcp.storeconnect.com`. Its sign-in page asks which store to connect,
then opens that store's own sign-in page, where you sign in with your personal
access token from the StoreConnect Console (**Agents** > **Connect an agent**).
One connection reaches one store. To work on another store, disconnect, then
sign in again and choose the other store.

Codex can ask you to sign in when you install the plugin. Otherwise, in the
ChatGPT desktop app, open **Settings**, then **MCP servers**, and select
**Authenticate** next to StoreConnect. Type `/mcp` in the composer, or in Codex
CLI, to see the connected servers. A sign-in lasts up to 12 hours; when it
expires, select **Authenticate** again.

### Without the plugin

Use this route in the IDE extension, or to use the skills without the plugin.
Do not set it up as well as the plugin. Add the connection, then sign in and
inspect it:

```shell
codex mcp add storeconnect --url https://mcp.storeconnect.com
codex mcp login storeconnect
codex mcp list
```

For a trusted implementation project, the same connection can live in a project
`.codex/config.toml` based on the public
[`codex.config.toml`](https://github.com/GetStoreConnect/ai/blob/main/templates/mcp/codex.config.toml)
template. It already holds the address, so nothing needs replacing. The IDE
extension, the ChatGPT desktop app, and Codex CLI share this configuration.
When a sign-in expires, run `codex mcp login storeconnect` again.

If Codex cannot complete native sign-in, stop and follow the current
StoreConnect and Codex documentation or an administrator-approved credential
interface. Credentials must never be committed or placed in prompts.

To connect directly to one store's own address instead, see
[Connect an AI agent to your store](https://support.storeconnect.com/article/connect-an-ai-agent-to-your-store).

After connecting, use a read-only live operation to verify the intended store,
environment, and identity. Follow the live tool schemas, stage writes, preview
where available, obtain explicit approval, and recheck the result.

See the full [MCP installation guide](https://github.com/GetStoreConnect/ai/blob/main/docs/mcp/install-and-verify.md).
