# StoreConnect MCP integration

StoreConnect provides one managed MCP connection address for every store,
`https://mcp.storeconnect.com`. Its sign-in page asks which store to connect.
Installing this repository's skills gives an agent StoreConnect guidance;
connecting MCP provides the live tools and schemas for one store.

## Safe defaults

- Connect only to `https://mcp.storeconnect.com`, exactly as written, with no
  path, port, query, or fragment. Choose the intended store on the sign-in
  page, including the store's path where several stores share a domain.
- Prefer the client's native OAuth flow.
- Use placeholders for customer domains and identifiers in public examples.
  A private client or partner project may retain required non-secret project
  configuration; credentials must never be committed or placed in prompts.
- Verify the connected store, environment, and identity with a read-only live
  operation before making a change.
- Treat the authenticated server's tool catalog and schemas as authoritative.
- Stage writes, inspect the returned summary, preview where available, obtain
  explicit approval, and recheck asynchronous results before reporting success.
- If an operation is not exposed by the live server, stop and ask the
  StoreConnect administrator for the supported workflow.

## Connect

1. Install the relevant skills or provider package. Every provider package
   already declares the connection.
2. Otherwise, add a remote server named `storeconnect` at
   `https://mcp.storeconnect.com`. See
   [connect and authenticate](connection-and-auth.md).
3. Complete the provider's native sign-in flow. Enter the store's address on
   the StoreConnect sign-in page, then sign in on the store's own page.
4. Verify the target with a read-only operation from the live server.

To connect directly to one store's own address instead, follow
[Connect an AI agent to your store](https://support.storeconnect.com/article/connect-an-ai-agent-to-your-store).

The root [`server.json`](../../server.json) provides portable Registry metadata.
Files under [`templates/mcp/`](../../templates/mcp/README.md) provide
provider-native, non-secret starting points.

## Documentation

- [Install and verify a client connection](install-and-verify.md)
- [Connect and authenticate](connection-and-auth.md)
- [Safe content-change workflow](content-change-workflow.md)
- [MCP Registry metadata](registry-metadata.md)
