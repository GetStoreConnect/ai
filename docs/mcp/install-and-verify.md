# Install and verify the StoreConnect MCP connection

StoreConnect MCP is a managed remote service. There is no local MCP server to
download or run. Skills and provider packages add guidance; the MCP connection
adds the live capabilities for one store.

## Before connecting

Every store connects through one address:

```text
https://mcp.storeconnect.com
```

Use it exactly as written, with nothing after `.com`. The address carries no
store or customer information, so the commands and templates below need no
substitution. The sign-in page asks which store to connect; enter the store's
address there, including the store's path where several stores share one
domain. The store's own sign-in page then asks for the personal access token
from the StoreConnect Console (**Agents** > **Connect an agent**). One
connection reaches one store. See
[connect and authenticate](connection-and-auth.md) for the sign-in rules.

Treat a customer's store address as client information. Public examples must
use placeholders. Do not copy a connection from another customer.

Use the provider's native OAuth or sign-in flow. If the installed client cannot
sign in, stop and follow the current StoreConnect and client documentation or
an administrator-approved credential interface. Credentials must never be
committed or placed in prompts, chat, shell history, or project instructions.

To connect directly to one store's own address instead, follow
[Connect an AI agent to your store](https://support.storeconnect.com/article/connect-an-ai-agent-to-your-store).

## Claude web, Desktop, and mobile

Add **StoreConnect Agent Skills** from the
[Claude directory](https://claude.ai/customize/plugins/id/8467d2f4-6bd5-4b19-a9e3-a353610db5f4%40anthropic-plugin-directory).
The plugin declares the StoreConnect connection. Open the plugin's
**Connectors** tab, connect StoreConnect, and complete sign-in. On a Team or
Enterprise plan, an Owner adds the connector for the organization first; each
member then connects with their own account. A sign-in lasts up to 12
hours; when it expires, connect again from the same tab.

You do not need to add the address as well. If you already added
`https://mcp.storeconnect.com` as a connector, Claude matches it to the
plugin's connection by address and shows one StoreConnect connection. A
connector you added earlier for a store's own address is a separate
connection; remove it if you no longer need it.

Without the plugin, open **Customize → Connectors → Add → Add custom
connector**, enter `https://mcp.storeconnect.com`, and complete sign-in. For
Team or Enterprise, an Owner or Primary Owner first adds the custom web
connector under **Organization settings → Connectors → Add → Custom → Web**;
each member then connects their own identity under **Customize → Connectors**. Follow
Anthropic's current
[custom connector guidance](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
for plan-specific UI.

Enable the connector only in conversations that need it. Never paste an access
secret into a conversation.

## Claude Code

The optional StoreConnect plugin is listed in the Claude directory as
**StoreConnect Agent Skills**. Added on claude.ai, it reaches Claude Code
through account sync when Claude Code is signed in with the same account. With
an API key, or for a scripted install, install it from the public marketplace
instead:

```bash
claude plugin marketplace add GetStoreConnect/ai \
  --sparse .claude-plugin providers/claude/storeconnect
claude plugin install storeconnect@storeconnect-ai
```

The plugin declares the StoreConnect connection. Run `/mcp` in Claude Code,
select the StoreConnect server, `plugin:storeconnect:storeconnect`, and sign
in. A sign-in lasts up to 12 hours; when `/mcp` shows that the server needs
authentication, sign in again there.

You do not need to add the address yourself. Claude Code matches servers and
connectors by address, so an entry you added for
`https://mcp.storeconnect.com` counts as the same connection: Claude Code
connects once, using your entry. An entry for a store's own address is a separate connection;
remove it if you no longer need it.

Without the plugin, add the connection and sign in:

```bash
claude mcp add --transport http --scope local \
  storeconnect https://mcp.storeconnect.com
claude mcp login storeconnect
claude mcp list
```

For a shareable project-scope declaration, copy
[`claude-code.mcp.json`](../../templates/mcp/claude-code.mcp.json) to the
project's `.mcp.json` and approve the project server.

## Codex

Install the optional StoreConnect plugin, then start a new session so Codex
discovers its skills. Codex CLI and Codex in the ChatGPT desktop app load
plugins; the Codex IDE extension does not, so use the portable root `skills/`
catalog and the manual connection below there.

```bash
codex plugin marketplace add GetStoreConnect/ai --ref main
codex plugin add storeconnect@storeconnect-ai
codex plugin list
```

The plugin declares the StoreConnect connection. Codex can ask you to sign in
when you install it. Otherwise, in the ChatGPT desktop app, open **Settings**,
then **MCP servers**, and select **Authenticate** next to StoreConnect; type
`/mcp` in the composer or in Codex CLI to see the connected servers. A sign-in
lasts up to 12 hours; when it expires, select **Authenticate** again.

For the IDE extension, or to use the skills without the plugin, add the
connection by hand, then sign in and inspect it. Do not set it up as well as
the plugin.

```bash
codex mcp add storeconnect --url https://mcp.storeconnect.com
codex mcp login storeconnect
codex mcp list
```

For a trusted implementation project, the same connection can live in a
project `.codex/config.toml` based on
[`codex.config.toml`](../../templates/mcp/codex.config.toml), which already
holds the address.

If Codex cannot complete native sign-in, stop and follow the current
StoreConnect and Codex documentation or an administrator-approved credential
interface.

## Gemini CLI

Google routes personal free, Google AI Pro, and Google AI Ultra users to
Antigravity CLI. Use Gemini CLI for supported Gemini Code Assist Standard or
Enterprise, Google Cloud, and paid-key workflows; see Google's
[transition announcement](https://github.com/google-gemini/gemini-cli/discussions/27274)
for the current audience split.

Install the extension from the latest release. Each release attaches the
provider directory as an archive with `gemini-extension.json` at its root, so
the repository URL works even though the manifest is nested in this monorepo;
to run unreleased changes, install `providers/gemini/storeconnect` from a
checkout instead.

```bash
gemini extensions install https://github.com/GetStoreConnect/ai
gemini extensions list
gemini
```

The extension declares the `storeconnect` connection, and the install asks you
to confirm the server it runs. Gemini CLI does not open the browser on its own;
sign in from the session:

```text
/mcp auth storeconnect
/mcp list
/mcp schema
```

A sign-in lasts up to 12 hours; when it expires, run `/mcp auth
storeconnect` again. Use `/agents list` to inspect the specialist agents loaded
from the extension.

To use the skills without the extension, add the connection with
`gemini mcp add --transport http --scope project storeconnect https://mcp.storeconnect.com`,
or copy [`gemini.settings.json`](../../templates/mcp/gemini.settings.json) into
a project `.gemini/settings.json`; the `httpUrl` key selects the streamable
HTTP transport. With the extension installed, an entry of your own named
`storeconnect` merges with the extension's, and your values win.

## Google Antigravity

The Antigravity package is a plugin that carries the skills and declares the
StoreConnect connection. Antigravity plugins load in the Antigravity App,
Antigravity CLI, Antigravity IDE, and the IDE extensions. For Antigravity CLI,
install it from a checkout; Antigravity keeps installed plugins under
`~/.gemini/config/plugins/`:

```bash
agy plugin install ./providers/antigravity/storeconnect
agy plugin list
```

To install it by hand, copy `providers/antigravity/storeconnect` to
`.agents/plugins/storeconnect/` in a workspace, or to
`~/.gemini/config/plugins/storeconnect/` for every workspace. For Antigravity
CLI, copy [`AGENTS.md`](../../templates/project-context/antigravity/AGENTS.md)
to the implementation repository root. For the Antigravity App or IDE, copy
[`storeconnect.md`](../../templates/project-context/antigravity/storeconnect.md)
to `.agents/rules/storeconnect.md`.

The plugin's connection appears as `storeconnect_storeconnect`, because
Antigravity puts the plugin name in front of each server a plugin declares.
StoreConnect remote OAuth support for Antigravity is preview until it has
passed live acceptance for the target store and installed Antigravity release.
In the Antigravity App, click **Customizations**, then **Installed**; under
**MCP Servers**, click **Authenticate** next to `storeconnect_storeconnect`,
complete sign-in in the browser, and paste the authorization code it shows into
**Enter authorization code**. In Antigravity CLI, use `/mcp` to inspect and
manage the connection and follow its sign-in prompt. A sign-in lasts up to
12 hours; when it expires, authenticate again the same way.

Do not also add a `storeconnect` entry to `.agents/mcp_config.json`. It would
not merge with `storeconnect_storeconnect`, so you would have two connections
with separate sign-ins and duplicate tools. To use the skills without the
plugin, install them with `npx skills add GetStoreConnect/ai -a antigravity`,
then merge the `storeconnect` entry from
[`antigravity.mcp-config.json`](../../templates/mcp/antigravity.mcp-config.json)
into the workspace `.agents/mcp_config.json` and retain the required
`serverUrl` key. If authentication is unavailable, stop and ask the
StoreConnect administrator rather than adding an undocumented credential.
Keep MCP permissions in **Ask** mode and approve write operations individually.

## GitHub Copilot CLI

Install the optional plugin and verify that its components loaded:

```bash
copilot plugin marketplace add GetStoreConnect/ai
copilot plugin install storeconnect@storeconnect-ai
copilot plugin list
```

In an interactive session, use `/agent` and `/skills list` to verify the
specialist agents and skills.

The plugin declares the `storeconnect` connection. Run `/mcp` to see it; when
it reports that authentication is needed, use `/mcp auth storeconnect`. A
sign-in lasts up to 12 hours; when the server shows `needs-auth` again,
rerun `/mcp auth storeconnect`. The declaration lists `"tools": ["*"]`
explicitly (the default full live tool selection) so the choice stays visible
in review; this selects tools and does not auto-approve calls. Keep
normal per-call approvals enabled.

In Copilot CLI, the plugin's `storeconnect` takes precedence over an entry of
the same name you added yourself. Copilot cloud agent and Copilot code review
do not support remote servers that sign in with OAuth, so they cannot use this
connection.

To use the skills without the plugin, base an untracked project `.mcp.json` on
[`copilot.mcp-config.json`](../../templates/mcp/copilot.mcp-config.json), trust
the intended workspace, then inspect the configuration source and server.
Substitute a concrete allowlist for `"tools": ["*"]` when the required live
tool names are known:

```bash
copilot mcp list --json
copilot mcp get storeconnect --json
```

For a deliberately user-global connection, use:

```bash
copilot mcp add storeconnect --type http \
  --url https://mcp.storeconnect.com --tools "*"
```

For one session, pass an otherwise untracked configuration with
`copilot --additional-mcp-config @/absolute/path/storeconnect.mcp.json`.

## Cursor

The Cursor package declares the StoreConnect connection in its `mcp.json`.
Cursor shows a plugin's server with a `plugin-` prefix and the plugin name, so
it appears as `plugin-storeconnect-storeconnect`. Complete sign-in when Cursor
prompts for it. A sign-in lasts up to 12 hours; Cursor asks you to sign in
again when it expires. Do not also copy the template into `.cursor/mcp.json`:
Cursor would show both entries, each with its own sign-in and duplicate tools.

Cursor asks for approval before using MCP tools. In Cursor 3.6 and later the
default **Auto-review** mode runs allowlisted tools at once and sends the rest
through a safety classifier; choose **Allowlist** in **Cursor Settings** >
**Agents** > **Approvals & Execution** to keep allowlist-only approval. Do not
use global `--approve-mcps` during initial setup. In the Agent CLI, `/plugin`
manages plugins and marketplaces.

To use the skills without the plugin, copy
[`cursor.mcp.json`](../../templates/mcp/cursor.mcp.json) to project
`.cursor/mcp.json` and complete sign-in when prompted. Cursor IDE and Agent CLI
share this configuration. Verify it with:

```bash
agent mcp list
agent mcp enable storeconnect
agent mcp login storeconnect
agent mcp list-tools storeconnect
agent mcp list
```

Inspect the configured project URL before enabling the server. To load the
optional package in one checkout-based CLI session, run from the monorepo root:

```bash
agent --plugin-dir ./providers/cursor/storeconnect
```

## Kiro

The Kiro package is a power in the Agent Plugins format. It carries the skills
and declares the StoreConnect connection. In Kiro IDE, open the Powers panel,
choose **Add Custom Power**, then **Import power from a repository URL**, and
enter
`https://github.com/GetStoreConnect/ai/tree/main/providers/kiro/storeconnect`.
In Kiro CLI, install it from a checkout:

```bash
git clone --depth 1 https://github.com/GetStoreConnect/ai.git storeconnect-ai
kiro-cli powers install ./storeconnect-ai/providers/kiro/storeconnect
```

Kiro manages the power's connection itself and shows it as
`power-storeconnect-storeconnect`. Do not also add a `storeconnect` entry to
Kiro's MCP settings: Kiro keeps the two apart, so you would have a second
connection with its own sign-in and a second copy of every tool.

StoreConnect MCP support for Kiro is preview until it has passed live acceptance
for the target store and installed Kiro release. In Kiro IDE, complete browser
sign-in when the connection starts and confirm it in the MCP panel. In Kiro CLI,
use `/mcp` to inspect status. A sign-in lasts up to 12 hours; when it
expires, sign in again, in Kiro CLI with
`/mcp auth power-storeconnect-storeconnect` (use the name `/mcp` shows).
Review each MCP tool request before approving it.

To use the skills without the power, install the portable skills from the
target implementation repository:

```bash
npx skills add GetStoreConnect/ai --agent kiro-cli --skill '*' --copy
```

Kiro's built-in agents and current CLI custom agents load workspace skills by
default. If `chat.disableInheritingDefaultResources` is enabled, add an explicit
`skill://.kiro/skills/**/SKILL.md` resource to each custom agent that needs the
catalog. Then merge the `storeconnect` entry from
[`kiro.mcp.json`](../../templates/mcp/kiro.mcp.json) into project
`.kiro/settings/mcp.json` or user `~/.kiro/settings/mcp.json`, keep
`autoApprove` empty, and sign in the same way; that entry appears as
`storeconnect`.

## Grok Build

The Grok package is a plugin: its manifest is at `.grok-plugin/plugin.json` and
its components sit at `skills/`, `commands/` and `agents/`, which is where xAI's
catalog scanner reads them. It also declares the StoreConnect connection in
`.mcp.json`. Once the plugin is listed in the [xAI plugin
marketplace](https://github.com/xai-org/plugin-marketplace), install it from
there and the commands, agents, and connection come with it. Grok also reads
Claude Code plugins, so StoreConnect's Claude plugin brings the same connection;
do not add a second `storeconnect` server by hand.

For a manual project install of the skills alone, note the asymmetry: the package
stores them at `skills/` because that is the plugin layout, while Grok discovers
*project* skills under `./.grok/skills/` and does not scan a project
`.agents/skills/` directory. Copy between the two:

```bash
git clone --depth 1 https://github.com/GetStoreConnect/ai.git storeconnect-ai
mkdir -p .grok/skills
cp -R storeconnect-ai/providers/grok/storeconnect/skills/. .grok/skills/
```

User-wide alternatives are `~/.grok/skills/` and `~/.agents/skills/`. Without
the plugin, add the connection from the implementation repository root and
inspect it:

```bash
grok mcp add --scope project --transport http \
  storeconnect https://mcp.storeconnect.com
grok mcp list
grok mcp doctor storeconnect
grok inspect
```

StoreConnect MCP support for Grok Build is preview until it has passed live
acceptance for the target store and installed Grok release. With the plugin or
the manual entry, start `grok`, open `/mcps`, select `storeconnect`, press
`i`, and complete browser sign-in. A sign-in lasts up to 12 hours; when it
expires, do the same again. Keep `permission_mode = "ask"` (the default) in the
user configuration and do not enable `/always-approve` for a production or
write-capable StoreConnect connection.

The URL-only form is in
[`grok.config.toml`](../../templates/mcp/grok.config.toml). Credentials must
never be committed.

## Agentforce Vibes

Agentforce Vibes support is experimental and currently targets the current
stable desktop extension for VS Code. Open the actual StoreConnect
implementation's Salesforce DX project root—not this supplemental repository
by itself—and complete Salesforce's
[setup checklist](https://developer.salesforce.com/docs/platform/agentforcevibes/guide/afv-user-setup.html).
Confirm the project has `sfdx-project.json`, current Salesforce CLI and
Extension Pack versions, the intended authorized org, and an active Vibes
entitlement. Agentforce Vibes IDE (formerly Code Builder) is not covered by
this recipe.

Open **Toolkit → MCP Servers → + Add Server → Switch to JSON** and merge the
`storeconnect` entry from
[`agentforce-vibes.mcp.json`](../../templates/mcp/agentforce-vibes.mcp.json)
into the workspace `.mcp.json`.

Keep `autoApprove` empty and complete the client's native sign-in flow. If sign-in
is unavailable, stop and follow the current StoreConnect and Agentforce Vibes
documentation or an administrator-approved credential interface. Use **Ask
every time** for initial acceptance; **Run safe defaults** is appropriate only
after read-only verification. Review and approve each StoreConnect write tool
request individually and never use **Bypass (trust all)**. The empty
`autoApprove` list does not override the session mode.

Disable unrelated MCP servers for the StoreConnect session so Vibes can use its
limited simultaneous tool budget on the task. Use Vibes only in a sandbox or
test store until connection, the exact
workspace `.mcp.json` location and accepted server fields, read-only identity
verification, staged changes, access management, and approval behavior have
passed live acceptance for the installed version.

Keep Vibes debug logging off during normal use. If diagnostics are required,
enable **Redact sensitive data** before reproducing the issue, then review logs
and full traces before sharing them. Never add traces to this repository. Ask
the StoreConnect administrator to reset access if an unredacted trace may have
captured sensitive data.

## Other MCP clients

Configure a remote Streamable HTTP server named `storeconnect` at
`https://mcp.storeconnect.com` and use the client's native OAuth or sign-in
flow. If the client cannot sign in, stop and follow the current StoreConnect
and client documentation or an administrator-approved credential interface.

Registry-aware clients can use the root [`server.json`](../../server.json),
which names the same address and asks for nothing.

## Verify without making a change

1. Confirm `storeconnect` is connected in the provider's MCP status view.
2. Inspect the tools and schemas advertised by the authenticated live server.
3. Use a read-only live operation to confirm the intended store, environment,
   and identity.
4. Stop after verification. A successful connection is not approval to write.

For writes, follow the [safe content-change workflow](content-change-workflow.md):
stage, review, preview where available, obtain explicit approval, submit, and
recheck the result.

## Troubleshooting

| Symptom | Safe next step |
|---|---|
| StoreConnect sign-in does not open or complete | Confirm the connection address is exactly `https://mcp.storeconnect.com`, with nothing after `.com`, and retry the provider's native sign-in action. |
| The sign-in page cannot connect the store | Check the store's address, including the store's path if it shares its domain. The store may also be on a release without agent connections. |
| Sign-in reports that the client's redirect address is not on the store's allow list | Stop. Ask StoreConnect support to list the client, giving the product name and the address shown with the refusal. |
| The address is refused because no store is configured at it, or because several stores share the domain | Use the store's own path in the address. Confirm it with the StoreConnect administrator. |
| Connection worked earlier but now returns an authentication error | Re-run the client's native sign-in action. |
| Gemini OAuth does not open or return | Retry from a local browser-capable session; browserless SSH and container sessions cannot complete its loopback flow. |
| Gemini ignores project MCP settings | Review the intended workspace with `/permissions`; untrusted workspaces do not load project MCP servers. |
| Connection succeeds but an operation is unavailable | Ask the StoreConnect administrator to review access; do not try another route or credential. |
| Two StoreConnect entries appear | One is usually an entry you added yourself, or a connection to a store's own address, beside the package's connection. Remove the entry you added so only the package's connection remains. |
| Tools differ from an example | Follow the authenticated live server; do not recreate or rename tools from memory. |
| Store, identity, or environment is wrong | Stop, disconnect, and sign in again, choosing the correct store and account. |

## Remove or replace a connection

Use the client's native removal command or delete only the `storeconnect` entry
from local configuration. Removing a client entry does not revoke server-side
access; ask the StoreConnect administrator to revoke access when required.

```bash
claude mcp remove storeconnect
codex mcp remove storeconnect
copilot mcp remove storeconnect
gemini mcp remove storeconnect --scope project
grok mcp remove storeconnect
```

`copilot mcp remove` removes only a user-level entry. Remove `storeconnect`
from the project `.mcp.json` and reload Copilot to remove a workspace entry.
The optional package has its own lifecycle:

```bash
copilot plugin update storeconnect
copilot plugin uninstall storeconnect
```

A connection a package declares goes when the package is uninstalled. For
Antigravity, remove any `storeconnect` entry you added to
`.agents/mcp_config.json`, then uninstall the plugin, which removes
`storeconnect_storeconnect`:

```bash
agy plugin uninstall storeconnect
```

Removing Gemini's project MCP entry does not remove the extension or the
connection it declares. To remove both, run:

```bash
gemini extensions uninstall storeconnect
```
