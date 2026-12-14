---
title: "Stateless MCP: finemcp supports the 2026-07-28 protocol"
description: "What the new MCP version changes, what finemcp ships in v0.2.0-rc.1, and how to try it."
date: 2026-12-07 09:00:00
tags: ["release", "protocol"]
---

The 2026-07-28 revision of the Model Context Protocol removes the `initialize` handshake. Every request now carries the protocol version and the client's capabilities, so a server keeps no per-connection state and any instance behind a load balancer can answer any request. finemcp `v0.2.0-rc.1` supports it and speaks it by default, side by side with `2025-11-25` and the older versions.

## What you get

- **No sessions.** Requests carry their own `_meta`; `server/discover` replaces the handshake. Horizontal scaling needs no sticky routing and no session store.
- **Asking the user, without a live connection.** A tool that needs input returns `input_required`; the client answers and retries. You write the handler once with `NeedInput`, and finemcp uses the same code for older clients that still do server-to-client requests. The retry state is encrypted and tied to the caller.
- **Long-running work as tasks.** Mark a tool with `WithTask(TaskPrefer)` and clients that support the tasks extension get a handle they can poll, update and cancel.
- **Subscriptions on demand.** List-changed notifications arrive only on a `subscriptions/listen` stream the client opens, over HTTP or stdio.
- **A client that follows along.** `client.Client` discovers the server, answers `input_required` with your handlers, follows tasks and listens for changes. It falls back to the handshake for older servers.

We checked the wire format against the official TypeScript and Python SDKs, including multi-round input, and fuzzed the new request path.

## Try it

```go
s := finemcp.NewServer("my-server", "1.0.0")
```

That is all: a server answers `2026-07-28` requests and the older handshake versions with no extra option. `client.New` speaks `2026-07-28` by default and falls back to the handshake when a server does not know it.

Test both protocols with one test body:

```go
mcptest.RunVersions(t, func(t *testing.T, newServer func(...mcptest.Option) *mcptest.Server) {
    ts := newServer(mcptest.WithTool("echo", handler))
    mcptest.AssertToolResult(t, ts.CallTool(t, "echo", args), want)
})
```

## What breaks

Elicitation now uses the spec's wire format (`message`, `requestedSchema`, `action`, `content`). Earlier finemcp versions used `prompt` and `value`, which no other SDK understands. If you decoded elicitation results by hand, update the field names. finemcp now needs Go 1.26.

`2026-07-28` is the default as of `v0.2.0-rc.1`; the older versions stay supported. `initialize` still negotiates `2025-11-25` and earlier, so existing clients keep working. If you pinned a protocol version in your own code or tests, check the [migration guide](/docs/migration/stateless-protocol/) for the full list of changes and a checklist.
