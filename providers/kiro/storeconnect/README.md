# StoreConnect for Kiro

This package is a Kiro power in the Agent Plugins format: 13 StoreConnect
skills and the StoreConnect connection. Installing it includes no
credentials, and nothing connects to a store until you sign in.

## Package layout

```text
plugin.json               manifest
mcp.json                  the StoreConnect connection
skills/<skill>/SKILL.md   13 skills
```

## Install

In Kiro IDE, open the Powers panel and choose **Add Custom Power**, then
**Import power from a repository URL**, and enter
`https://github.com/GetStoreConnect/ai/tree/main/providers/kiro/storeconnect`.
From a checkout, choose **Import power from a folder** and select
`providers/kiro/storeconnect`.

In Kiro CLI, install the power from a checkout:

```shell
git clone --depth 1 https://github.com/GetStoreConnect/ai.git storeconnect-ai
kiro-cli powers install ./storeconnect-ai/providers/kiro/storeconnect
```

Inside a chat session, `/powers install <path>` does the same.

### Skills without the power

To use the skills on their own, install the portable catalog at project
scope from the target implementation repository:

```shell
npx skills add GetStoreConnect/ai --agent kiro-cli --skill '*' --copy
```

Kiro also supports user-level skills under `~/.kiro/skills/`. Confirm the
StoreConnect skills appear in the session's skill listing before relying on
them.

Kiro's built-in agents load workspace and global skills automatically. Current
Kiro CLI custom agents also inherit those default resources unless
`chat.disableInheritingDefaultResources` is enabled. When inheritance is
disabled, or when intentionally scoping a custom agent, add only the required
skill resources, for example:

```json
{
  "resources": [
    "skill://.kiro/skills/**/SKILL.md"
  ]
}
```

For optional project guidance, copy the public
[`storeconnect.md`](https://github.com/GetStoreConnect/ai/blob/main/templates/project-context/kiro/storeconnect.md)
starter to `.kiro/steering/storeconnect.md` and add only non-secret project
facts.

## Connect MCP

The power declares the StoreConnect connection, so you do not add an address
or edit Kiro's MCP settings. Kiro manages the connection with the power and
shows it as `power-storeconnect-storeconnect`.

StoreConnect has one connection address for every store,
`https://mcp.storeconnect.com`. Its sign-in page asks which store to connect,
then opens that store's own sign-in page, where you sign in with your personal
access token from the StoreConnect Console (**Agents** > **Connect an agent**).
One connection reaches one store. To work on another store, disconnect, then
sign in again and choose the other store.

StoreConnect MCP support for Kiro is preview until it has passed live acceptance
for the target store and installed Kiro release. In Kiro IDE, complete browser
sign-in when the connection starts, and confirm it in the MCP panel. In Kiro
CLI, use `/mcp` to inspect its status. Review each MCP tool request before
approving it.

A sign-in lasts up to 12 hours. When it expires, sign in again: in Kiro IDE,
complete the browser sign-in when Kiro asks; in Kiro CLI, run
`/mcp auth power-storeconnect-storeconnect`, using the name `/mcp` shows.

Do not also add a `storeconnect` entry to `.kiro/settings/mcp.json`. Kiro keeps
the power's connection apart from entries you add, so a manual entry gives you a
second connection with its own sign-in and a second copy of every tool.

The public
[`kiro.mcp.json`](https://github.com/GetStoreConnect/ai/blob/main/templates/mcp/kiro.mcp.json)
template is only for using the skills without the power. Merge its
`storeconnect` entry into project `.kiro/settings/mcp.json` or user
`~/.kiro/settings/mcp.json`, and keep `autoApprove` empty. It already holds the
address, so nothing needs replacing. Credentials must never be committed.

If the installed client cannot sign in, stop and follow the current
StoreConnect and Kiro documentation or an administrator-approved credential
interface.

To connect directly to one store's own address instead, see
[Connect an AI agent to your store](https://support.storeconnect.com/article/connect-an-ai-agent-to-your-store).
That is a separate connection from the power's.

After connecting, use a read-only live operation to verify the intended store,
environment, and identity. Follow the live schemas, review the proposed
outcome, use a supported preview where available, obtain explicit approval, and
verify the result. StoreConnect and Salesforce synchronize asynchronously;
wait, re-read and never repeat a write merely because it is not visible yet.

See the full [MCP installation guide](https://github.com/GetStoreConnect/ai/blob/main/docs/mcp/install-and-verify.md).
