# Connect StoreConnect MCP

Use this procedure when a user asks to connect a StoreConnect store and no StoreConnect tools are
currently visible.

Installing these skills does not connect anything. The operator must explicitly sign in and
confirm which store the connection reaches.

## Contents

- [Find the StoreConnect connection](#find-the-storeconnect-connection)
- [Identify the store](#identify-the-store)
- [Sign in](#sign-in)
- [The tool surface is per-connection, not fixed](#the-tool-surface-is-per-connection-not-fixed)
- [Verify before writing](#verify-before-writing)
- [Use the reviewed write workflow](#use-the-reviewed-write-workflow)
- [When to use Salesforce tooling](#when-to-use-salesforce-tooling)

## Find the StoreConnect connection

StoreConnect has one connection address for every store, `https://mcp.storeconnect.com`. Its
sign-in page asks which store to connect.

1. Look for a connection named `storeconnect` in the AI client's list of connections. Some
   clients put the package name in front of a connection a package declares, so a name such as
   `plugin-storeconnect-storeconnect` or `storeconnect_storeconnect` is the same connection.
   Packages that declare the StoreConnect connection put it there, so signing in is the only
   step.
2. If no StoreConnect connection is listed, stop and tell the operator. Point them to the setup
   steps for their client: the README of the package they installed, or the StoreConnect help
   article named below. Do not edit client configuration files, and do not connect to any other
   address.
3. One connection reaches one store at a time. To work on another store, the operator
   disconnects, then signs in again and chooses the other store.

The StoreConnect help article
[Connect an AI agent to your store](https://support.storeconnect.com/article/connect-an-ai-agent-to-your-store)
also covers connecting directly to one store's own address. Do not set up a direct connection
from these instructions; point an operator who needs one to that article.

## Identify the store

Before sign-in, ask the operator which store they intend to work on: its name and its home page
address. Keep both to confirm the store after sign-in.

Where several stores share one domain, each store is served at its own path, and that path is
part of the store's address: `store.example.com/au` is a different store from
`store.example.com`. A store path is one segment directly after the host. If the operator gave a
deeper address, such as a product or category page, ask for the store's home page address. Do not
shorten it yourself: the first segment can be a store path or an ordinary page of the root store,
and a wrong guess names a different customer's store.

Treat customer hostnames and store identifiers as customer information. They may be retained in
the access-restricted project configuration used by that client or partner, but must not be copied
into public examples, logs, issues, or shared instructions. Use `store.example.com` in public
material. The StoreConnect connection address is public and is not customer information.

## Sign in

Prefer the client's native sign-in action for the `storeconnect` connection:

1. Start the client's sign-in action. A StoreConnect sign-in page opens in the browser.
2. On that page, the operator enters the store's address. Never enter or guess it for them.
3. The browser then opens the store's own sign-in page. The operator checks that it names the
   intended store, then completes authentication there and only there.

When the operator asks where to get the value that page asks for, point them to the StoreConnect
Console: **Agents** > **Connect an agent**, then copy **Your personal access token**. The sign-in
page labels its box **API Token**; it is the same value. Do not send the operator to Setup > Users
or their User record first: the **API Token** field is not on the standard page layout, so it is
usually invisible there. It is not a Salesforce security token or a connected-app Consumer Key, and
StoreConnect support does not issue it. If the panel says agent
access is not turned on, a StoreConnect administrator turns it on from **Agents** > **Manage agent
access**.

Sign-in binds the session to the one store chosen. Never use a connection signed in to one store
for work on another.

If either sign-in page refuses the connection, report the message it shows to the operator. Do not
retry with an altered store address, try another connection address, or fall back to a credential
the operator did not supply.

Sign-in also refuses a user who holds no Content Changes store role, at editor or approver level,
for this store, with `This user has no editing access to this store.` Report it to the operator: a
StoreConnect administrator assigns that role, and then the operator signs in again.

Do not request, repeat, copy, or store credentials in chat, URLs, commands, screenshots,
repository files, project instructions, or example configuration. Do not invent header formats or
token schemes. If the client's supported sign-in flow is unavailable, stop and direct the operator
to the current StoreConnect and client documentation.

## The tool surface is per-connection, not fixed

- After connecting, read the live tool list and each tool's current schema. That is the only authoritative statement of what this connection can do.
- The visible surface is filtered by what the connected credential is permitted to do. A shorter list than expected means narrower permissions, not a broken or older store.
- The permissions come from the **API Scopes** on the user's store roles, read once at sign-in and fixed for that session. A connection with no tools, or without a tool the operator expects, means the role had no matching scopes at sign-in. The fix is for an administrator to set the scopes, then for the operator to disconnect and sign in again, choosing the same store; reconnecting without a new sign-in keeps the old permissions.
- A `401` response means the credential is missing, invalid, or expired: sign in again. A `403` response means the credential is valid but the user holds no editing role for this store. Signing in again does not help until an administrator assigns the role.
- Never infer a capability from another StoreConnect store, from an earlier session, or from a static example. Never assemble a call from a remembered tool name.

## Verify before writing

1. Inspect the client's connection status and live tool list.
2. Use a read-only operation to confirm the intended store and environment, and show the result to the operator.
3. Compare the connected store with the store the operator named. If they differ, stop and ask the operator to disconnect.
4. Stop after verification unless the user asked for a change.

## Use the reviewed write workflow

Nothing an agent submits should be treated as live until the supported review
workflow reports that outcome and the storefront has been verified.

1. **Prepare.** Use the connected tool's current schema to group related
   supported edits into one reviewable change.
2. **Preview.** Open the URL returned by the tool without modifying or sharing
   it, and verify the rendered outcome.
3. **Submit for review.** This requires the user's explicit, current approval
   for the exact previewed change. Never fabricate, infer, rewrite, or replay
   approval.
4. **Verify the public outcome.** Read the status returned by the supported
   workflow, allow synchronization to complete, and verify the live storefront
   after an authorized person completes any required administrative review.

If validation rejects a change, fix the reported cause rather than retrying it
unchanged. StoreConnect and Salesforce synchronize asynchronously; wait,
re-read and never repeat a write merely because it is not visible yet.

## When to use Salesforce tooling

Treat the live connected tool list as authoritative. If the supported
StoreConnect tools do not expose the required configuration or metadata
operation, route to `storeconnect-salesforce-data`,
`storeconnect-sync-deploy`, or `storeconnect-apex-integration` as appropriate.
Do not probe for hidden tools or construct a raw service request.
