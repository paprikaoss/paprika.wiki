🇺🇸 English | [🇧🇷 Português](Arquitetura)

# Architecture

```
 agent (Claude Code, Cursor…)              human (browser)
        │ MCP stdio | Streamable HTTP /mcp        │ WebSocket /ws
        ▼                                         ▼
 ┌──────────────────────── server (paprika, Go) ───────────┐
 │ MCP (JSON-RPC) ──┐                      ┌── HTTP API + /ws │
 │                  ▼                      ▼                  │
 │        Store (internal/core: applyOps + History, SQLite)   │
 └───────────────────────────┬────────────────────────────────┘
                             ▼
             paprika.db (SQLite) ── import/export ── design.paprika.json (git)
```

- **One write path**: the canvas, MCP and the HTTP API all produce the same operations, applied by `applyOps` in one transaction with its inverse for undo.
- **SQLite is the source of truth**; `.paprika.json` only goes in and out through import and export.
- **One style engine** (`nodeStyle`): what the agent sees in a screenshot is what the human sees and what the code export produces.
- **Local first**: loopback only, no login in this version.

| Where | What |
|---|---|
| [`server/`](https://github.com/leonardo-moraes360/paprika/tree/main/server) | Go server: HTTP (Gin), CLI (Cobra), MCP, SQLite |
| [`packages/core`](https://github.com/leonardo-moraes360/paprika/tree/main/packages/core) | TypeScript core (schema, `applyOps`, history, styles), ported to Go |
| [`apps/web`](https://github.com/leonardo-moraes360/paprika/tree/main/apps/web) | The app: TanStack Start + UI SDK |
| [`crates/`](https://github.com/leonardo-moraes360/paprika/tree/main/crates) | Rust: WASM canvas renderer, team sync sidecar |
| [`apps/site`](https://github.com/leonardo-moraes360/paprika/tree/main/apps/site) | paprikaspice.org |

## Decisions (ADRs)

| # | Decision |
|---|---|
| 0001 | [Go server with SQLite storage](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0001-go-server-sqlite.md) |
| 0002 | [Canvas renderer in Rust/WASM (WebGPU with a CPU fallback)](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0002-canvas-renderer-rust-wasm.md) |
| 0003 | [Tailwind CSS for the canvas app UI](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0003-tailwind-css.md) |
| 0004 | [Peer-to-peer team sync (Iroh transport, Loro CRDT, Rust sidecar)](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0004-p2p-team-sync.md) |
| 0005 | [shadcn components on Paprika's closed theme](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0005-shadcn-ui.md) |
| 0006 | [Astro (static) for the site](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0006-astro-site.md) |
| 0008 | [Open a workspace one page at a time](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0008-page-snapshots.md) |
| 0009 | [The web app on TanStack Start and the UI SDK](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0009-web-app-tanstack-ui-sdk.md) |
| 0010 | [Any shape holds children through a frame outline](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0010-frame-outline.md) |
| 0011 | [Grid layout on frames](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0011-grid-layout.md) |
| 0012 | [Server rendering without Chromium](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0012-server-render-without-chromium.md) |
| 0013 | [Sprite nodes for pixel art](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0013-sprite-nodes.md) |
| 0014 | [SQLite migrations with goose](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0014-sqlite-migrations-goose.md) |
| 0015 | [Access control, encryption at rest and encrypted backups](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0015-access-encryption-backups.md) |
| 0016 | [Server text beyond Inter: fonts on demand, shaping in Go](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0016-server-text-beyond-inter.md) |

## Read more

- [Architecture](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/architecture.md)
- [Go server](https://github.com/leonardo-moraes360/paprika/blob/main/server/README.md)
- [Performance](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/performance.md)
