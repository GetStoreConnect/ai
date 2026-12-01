# StoreConnect for Gemini CLI

This package provides StoreConnect skills, project context, and Gemini CLI
specialist agents, and declares the StoreConnect connection. Installing it
includes no credentials, and nothing connects to a store until you sign in.

Google routes personal free, Google AI Pro, and Google AI Ultra users to
Antigravity CLI. Use this Gemini CLI package for supported Gemini Code Assist
Standard or Enterprise, Google Cloud, and paid-key workflows; use the separate
StoreConnect Antigravity package for the personal tiers.

## Install

Install from the latest release:

```shell
gemini extensions install https://github.com/GetStoreConnect/ai
gemini extensions list
```

Each release attaches this provider directory as a single archive with
`gemini-extension.json` at its root, which is what lets the repository URL
work even though the manifest is nested in this monorepo. To run unreleased
changes, install the provider directory from a checkout instead:

```shell
git clone --depth 1 https://github.com/GetStoreConnect/ai.git storeconnect-ai
gemini extensions install ./storeconnect-ai/providers/gemini/storeconnect
```

Use `/agents list` to inspect the specialist agents loaded from the
extension.

## Connect MCP

The extension declares the StoreConnect connection, `storeconnect`, at
`https://mcp.storeconnect.com`, so you do not add an address. When you install
or update the extension, Gemini CLI lists the StoreConnect server among the
servers the extension runs and asks you to confirm.

StoreConnect has one connection address for every store,
`https://mcp.storeconnect.com`. Its sign-in page asks which store to connect,
then opens that store's own sign-in page, where you sign in with your personal
access token from the StoreConnect Console (**Agents** > **Connect an agent**).
One connection reaches one store. To work on another store, disconnect, then
sign in again and choose the other store.

Gemini CLI does not open the browser on its own; it reports that
`storeconnect` needs authentication. Start `gemini` and sign in:

```text
/mcp auth storeconnect
/mcp list
/mcp schema
```

A sign-in lasts up to 12 hours. When it expires, run `/mcp auth
storeconnect` again.

### Without the extension

The public
[`gemini.settings.json`](https://github.com/GetStoreConnect/ai/blob/main/templates/mcp/gemini.settings.json)
template is only for using the skills without the extension. It holds the same
connection for a project's `.gemini/settings.json`; its `httpUrl` key selects
the streamable HTTP transport. To add it from the command line instead:

```shell
gemini mcp add --transport http --scope project \
  storeconnect https://mcp.storeconnect.com
```

If you keep such an entry while the extension is installed, Gemini CLI treats
the two as one `storeconnect` server and uses your settings.

If Gemini cannot complete native sign-in, stop and follow the current
StoreConnect and Gemini documentation or an administrator-approved credential
interface. Credentials must never be committed.

To connect directly to one store's own address instead, see
[Connect an AI agent to your store](https://support.storeconnect.com/article/connect-an-ai-agent-to-your-store).

After connecting, use a read-only live operation to verify the intended store,
environment, and identity. Follow the live schemas, stage writes, preview where
available, obtain explicit approval, and recheck the result.

See the full [MCP installation guide](https://github.com/GetStoreConnect/ai/blob/main/docs/mcp/install-and-verify.md).
