---
title: "v0.2.0-beta.1"
description: "MCP 2026-07-28 (stateless) support, opt-in; 2025-11-25 remained the default."
date: 2026-12-07
---

Pre-release. Requires Go 1.26.

## Added

- MCP `2026-07-28` support, opt-in through `WithSupportedVersions`; `2025-11-25` stayed the default in this beta.
- Multi-round-trip requests (`input_required`) for tools, prompts and resources.
- The tasks extension, and `subscriptions/listen` over Streamable HTTP and stdio, with `Client.Listen`.
- Interop verified against the official TypeScript and Python SDKs.

## Breaking

- The elicitation wire format now matches the spec: `message`, `requestedSchema`, `action` and `content`. Earlier versions used `prompt` and `value`.

See the [announcement](/blog/stateless-mcp-2026-07-28/) for details.
