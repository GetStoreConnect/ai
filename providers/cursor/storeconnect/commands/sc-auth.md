---
description: Sign in to one store now and confirm the store, environment, and signed-in identity. For platform and tool-selection rules, load `storeconnect-platform`.
argument-hint: "[store address]"
---

<!-- Generated from shared/commands. Do not edit this copy. -->

# Connect and verify a StoreConnect store

Establish a verified connection to exactly one StoreConnect store. Follow
`storeconnect-platform` for platform context.

## Identify the store

1. Take the store's home page address from the argument. If none was supplied,
   ask which store to connect, by name and home page address, and stop until it
   is provided. Never guess a hostname, reuse a hostname from an earlier
   session, or derive one from a project file.
2. Where several stores share one domain, each is served at its own path, and
   that path is part of the store's address: `store.example.com/au` is a
   different store from `store.example.com`. A store path is one segment
   directly after the host. If the user gave a deeper address, such as a
   product or category page, ask for the store's home page address rather than
   shortening it yourself.

## Sign in

1. Find the StoreConnect connection, `storeconnect`, in this product's list of
   connections. Some products put the package name in front of a connection a
   package declares, so a name such as `plugin-storeconnect-storeconnect` or
   `storeconnect_storeconnect` is the same connection. Its address is
   `https://mcp.storeconnect.com`, one address for every store. If it is not listed, stop and tell the user to follow the setup
   steps for their product in the README of the package they installed. Do not
   edit configuration files or connect to any other address.
2. Start the product's native sign-in action for that connection. Prefer the
   browser-based flow.
3. On the StoreConnect sign-in page, the user enters the store's address from
   "Identify the store". Never enter or guess it for them.
4. The browser then opens the store's own sign-in page. Ask the user to check
   that it names the intended store and to complete authentication there and
   only there.
5. If native sign-in is unavailable, stop and follow the current StoreConnect
   and client documentation or ask the StoreConnect administrator. Do not
   construct headers, name or request token material, or switch to an
   undocumented credential mechanism.
6. If either sign-in page refuses the connection, stop and report the message it
   shows to the user. Do not retry with an altered store address or try another
   connection address.
7. If sign-in is refused with `This user has no editing access to this store.`,
   stop. The user holds no Content Changes store role for this store. Report it;
   a StoreConnect administrator assigns the role, then the user signs in again.

## Verify before trusting the connection

1. Call one read-only operation from the live server.
2. Report back the store name, the environment, and the signed-in identity, and
   ask the user to confirm all three are the intended target. Compare the store
   with the one from "Identify the store"; if they differ, stop and ask the user
   to disconnect.
3. List the tool names the live server advertises. Treat that runtime catalog
   as authoritative and do not assume a tool exists because a reference
   mentions it.
4. Do not propose or perform any write until the user has confirmed the target.

## Boundaries

- Connect one store per session. To change store, disconnect first and rerun
  this command, choosing the other store at sign-in; never hold two store
  connections at once.
- Treat the store's address as customer information. A private client or
  partner project may retain it in access-restricted project configuration.
  Sanitize it from public examples, logs, issues, and shared instructions.
- Never commit or repeat credentials or manually constructed authorization
  values.
- On an authentication error (`401`), rerun the product's native sign-in action
  rather than switching credential mechanisms. A `403` means the user holds no
  editing role for this store; signing in again does not help until an
  administrator assigns one.
- If sign-in succeeds but a needed operation is unavailable, report the gap and
  ask the StoreConnect administrator for access. Tool permissions come from the
  role's API Scopes, read at sign-in, so after the administrator changes them
  the user disconnects and signs in again. Do not work around the
  boundary with another endpoint, another credential, or a direct data write.
