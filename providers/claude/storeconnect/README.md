# StoreConnect Agent Skills for Claude

This package provides StoreConnect skills, specialist agents, and slash commands
for Claude Code, Cowork, and the Claude web, desktop, and mobile apps. It also
declares the StoreConnect connection, so Claude can work on a store once you
sign in and choose it. Installing the package connects nothing by itself and
includes no credentials.

## Install

Install from one source only. Both sources provide the same plugin.

### From the Claude directory

StoreConnect Agent Skills is listed in Anthropic's plugin directory. In Claude,
open **Customize**, then **Plugins**, search for StoreConnect, and select
**Add**, or open the
[directory listing](https://claude.ai/customize/plugins/id/8467d2f4-6bd5-4b19-a9e3-a353610db5f4%40anthropic-plugin-directory)
directly. Claude Code receives the plugin through account sync when it is
signed in with the same claude.ai account.

In the Claude web, desktop, and mobile apps, the specialist agents are not used
and the slash commands load as skills.

### From this repository

Use this source for Claude Code signed in with an API key. In Claude Code, run:

```text
/plugin install storeconnect --marketplace GetStoreConnect/ai
```

For a scripted install and other options, follow Claude Code's
[plugin install guide](https://code.claude.com/docs/en/plugins/install).

## Connect a store

The plugin declares one connection, `storeconnect`, at
`https://mcp.storeconnect.com`. That address serves every StoreConnect store,
and its sign-in page asks which store to connect. You do not add or configure
anything.

1. Start the sign-in. In the Claude web, desktop, and mobile apps and in
   Cowork, open the plugin's **Connectors** tab and connect StoreConnect. On a
   Team or Enterprise plan, an Owner adds the connector for the organization
   first, and each member then connects with their own account. In Claude
   Code, run `/mcp`, select the StoreConnect server
   (`plugin:storeconnect:storeconnect`), and sign in.
2. On the StoreConnect sign-in page, enter your store's address. Where several
   stores share one domain, include your store's path.
3. On your store's own sign-in page, check that it names the store you expect,
   then sign in with your personal access token from the StoreConnect Console
   (**Agents** > **Connect an agent**).
4. Run `/storeconnect:sc-auth`, or ask Claude which store and environment it
   is connected to, and check the answer before asking for any change.

One connection reaches one store. To work on a different store, disconnect,
then sign in again and choose the other store.

A sign-in lasts up to 12 hours. When it expires, sign in again the same
way: from the plugin's **Connectors** tab, or with `/mcp` in Claude Code.

You do not need to add the address yourself. If you already added
`https://mcp.storeconnect.com` as a connector, Claude matches it to the
plugin's connection by address and shows StoreConnect once. A connection you
set up earlier to your store's own address is separate: it stays as a second
StoreConnect entry until you remove it.

Never paste your token into a chat message, a prompt, or a file. If sign-in
does not complete, stop and follow the current StoreConnect and Claude
documentation rather than working around it.

To connect directly to one store's own address instead, see
[Connect an AI agent to your store](https://support.storeconnect.com/article/connect-an-ai-agent-to-your-store).

## What the plugin runs and sends

- The plugin contains no hooks, scripts, or programs, and stores nothing
  itself. In Claude Code and Cowork, its skills can ask Claude to run tools you
  already have, such as the Salesforce CLI (`sf`) and `storeconnect-cli`,
  against an org or store you name, under your normal permission settings.
  Those requests go to that org or store.
- The theme-review agent and skill read public pages of the storefront you
  name.
- Nothing is sent to StoreConnect until you sign in. After that, the requests
  Claude makes through the connection go to StoreConnect at
  `https://mcp.storeconnect.com`, for the one store you chose.
- What Claude can read and change is limited by your StoreConnect store role.
  Claude stages changes, shows you each one, and waits for your explicit
  approval. A person with an approver role publishes the change in Salesforce.

## Commands

| Command | Purpose |
|---|---|
| `/storeconnect:sc-auth` | Sign in to one store and verify store, environment, and identity |
| `/storeconnect:sc-publish` | Review, approve, submit, and verify a staged change |
| `/storeconnect:sc-theme-review` | Run the read-only theme and storefront audit |

Run `/storeconnect:sc-auth` before any command that reads or writes store data.

The included theme-review agent is restricted to local read and public-web
inspection tools. Use the main session with an explicitly read-only
StoreConnect identity when a review also needs live store data.
