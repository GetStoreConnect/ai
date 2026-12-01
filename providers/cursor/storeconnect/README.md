# StoreConnect for Cursor

This package provides StoreConnect skills, specialist agents, and slash commands
for Cursor, and declares the StoreConnect connection. Installing it includes no
credentials, and nothing connects to a store until you sign in.

## Install

Teams and Enterprise administrators can import the Git repository through
**Cursor Dashboard → Plugins → Team Marketplaces → Add Marketplace → Import
from Repo**. Members then install `storeconnect` from **Customize**.

For a local package test, place this directory at
`~/.cursor/plugins/local/storeconnect` and reload Cursor.

For a checkout-based Agent CLI session, run this from the monorepo root:

```shell
agent --plugin-dir ./providers/cursor/storeconnect
```

Marketplace-installed components are managed through **Customize**. In the
Agent CLI, `/plugin` manages plugins and marketplaces.

## Commands

| Command | Purpose |
|---|---|
| `/sc-auth` | Sign in to one store and verify store, environment, and identity |
| `/sc-publish` | Review, approve, submit, and verify a staged change |
| `/sc-theme-review` | Run the read-only theme and storefront audit |

Run `/sc-auth` before any command that reads or writes store data. Some Cursor
releases have not surfaced plugin commands in the slash menu; when that happens,
ask for the same procedure by name instead, because the skills carry it too.

## Connect MCP

The plugin declares the StoreConnect connection in `mcp.json`, at
`https://mcp.storeconnect.com`, so you do not add an address. Cursor shows a
plugin's server with a `plugin-` prefix and the plugin name, so this one
appears as `plugin-storeconnect-storeconnect`.

StoreConnect has one connection address for every store,
`https://mcp.storeconnect.com`. Its sign-in page asks which store to connect,
then opens that store's own sign-in page, where you sign in with your personal
access token from the StoreConnect Console (**Agents** > **Connect an agent**).
One connection reaches one store. To work on another store, disconnect, then
sign in again and choose the other store.

Complete native sign-in when Cursor prompts for it. A sign-in lasts up to 12
hours; Cursor asks you to sign in again when it expires.

Do not also copy the template below into `.cursor/mcp.json`. A plugin's server
never shares a name with one you add, so Cursor would show both, each with its
own sign-in and its own copy of every tool.

Cursor asks for approval before using MCP tools. In Cursor 3.6 and later, the
default **Auto-review** mode runs allowlisted tools at once and sends the rest
through a safety classifier. To keep allowlist-only approval for StoreConnect,
choose **Allowlist** in **Cursor Settings** > **Agents** > **Approvals &
Execution**. Do not use global `--approve-mcps` during initial setup.

### Without the plugin

The public
[`cursor.mcp.json`](https://github.com/GetStoreConnect/ai/blob/main/templates/mcp/cursor.mcp.json)
template is only for using the skills without the plugin. Copy it to project
`.cursor/mcp.json`. It already holds the address, so nothing needs replacing.
Complete native sign-in when prompted. Cursor IDE and the Agent CLI share this
configuration:

```shell
agent mcp list
agent mcp enable storeconnect
agent mcp login storeconnect
agent mcp list-tools storeconnect
agent mcp list
```

Inspect the configured project URL before enabling the server.

If Cursor cannot complete native sign-in, stop and follow the current
StoreConnect and Cursor documentation or an administrator-approved credential
interface.

If a sign-in page refuses with `This client's redirect address is not on this
store's allow list.`, it shows the address it turned away. Some Cursor
installations send `cursor://anysphere.cursor-mcp/oauth/callback`. Give that
address and the product name to StoreConnect support.

To connect directly to one store's own address instead, see
[Connect an AI agent to your store](https://support.storeconnect.com/article/connect-an-ai-agent-to-your-store).

After connecting, use a read-only live operation to verify the intended store,
environment, and identity. The live tools and schemas are authoritative. Stage
writes, preview where available, obtain explicit approval, and recheck the
result.

See the full [MCP installation guide](https://github.com/GetStoreConnect/ai/blob/main/docs/mcp/install-and-verify.md).
Credentials must never be committed.
