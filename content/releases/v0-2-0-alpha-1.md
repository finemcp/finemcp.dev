---
title: "v0.2.0-alpha.1"
description: "First build with the MCP 2026-07-28 stateless protocol: server core, Streamable HTTP and client."
date: 2026-12-05
---

Pre-release.

## Added

- Server core for the MCP `2026-07-28` stateless protocol.
- Stateless Streamable HTTP transport and client.
- JSON Schema 2020-12 composition in middleware, and OpenTelemetry trace context carried in `_meta`.

## Breaking

- Go 1.26 is now required, and OpenTelemetry is bumped to v1.47.0.
