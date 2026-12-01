# MCP Registry metadata

The root [`server.json`](../../server.json) is portable metadata for clients
that understand the official MCP Registry format. It describes how to connect
to StoreConnect's managed remote MCP service; it is not a local server package
or a client configuration file.

The official Registry is currently a preview. Treat this file as prepared
metadata until the entry is actually published; successful schema validation
does not prove that its website or remote endpoint is live.

## Connection address

The remote URL is StoreConnect's one connection address for every store, with
no variables:

```text
https://mcp.storeconnect.com
```

Its sign-in page asks which store to connect, so an installer asks the user for
nothing. A customer hostname or credential must never be added to
`server.json`.

The examples under [`templates/mcp/`](../../templates/mcp/README.md) hold the
same address in each provider's native configuration shape.

## Maintenance rules

- Keep the Registry schema URL pinned to a reviewed revision.
- Keep the human-facing title stable as
  `StoreConnect — Store & Website Builder`. The live server presents its own
  per-store runtime title after connection; the Registry title does not need
  to match it.
- Keep the remote URL exactly `https://mcp.storeconnect.com`, with no path,
  port, query, fragment, or variable.
- Do not add credentials, authorization headers, or a static tool catalog.
- Clients must discover the available tools and schemas from the authenticated
  live server.
- Keep the entry remote-only unless StoreConnect publishes a supported local
  server artifact.
- Treat changes to the namespace, transport, URL template, authentication
  expectation, or service version as compatibility changes requiring review.
- Confirm the deployed MCP implementation version immediately before
  publication. Every published metadata revision must use a new, unique
  Registry version; a published version cannot be edited in place.
- Do not publish until the public `websiteUrl`, namespace ownership, and the
  connection address have passed their release checks.

See the official MCP documentation for
[remote server metadata](https://modelcontextprotocol.io/registry/remote-servers)
and the
[Registry publishing flow](https://modelcontextprotocol.io/registry/quickstart).
