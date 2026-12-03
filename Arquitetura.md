[🇺🇸 English](Architecture) | 🇧🇷 Português

# Arquitetura

```
 agente (Claude Code, Cursor…)             pessoa (navegador)
        │ MCP stdio | Streamable HTTP /mcp        │ WebSocket /ws
        ▼                                         ▼
 ┌──────────────────────── servidor (paprika, Go) ─────────┐
 │ MCP (JSON-RPC) ──┐                      ┌── API HTTP + /ws │
 │                  ▼                      ▼                  │
 │        Store (internal/core: applyOps + History, SQLite)   │
 └───────────────────────────┬────────────────────────────────┘
                             ▼
             paprika.db (SQLite) ── import/export ── design.paprika.json (git)
```

- **Um só caminho de escrita**: o canvas, o MCP e a API HTTP produzem as mesmas operações, aplicadas por `applyOps` numa transação com a inversa para desfazer.
- **O SQLite é a fonte da verdade**; o `.paprika.json` só entra e sai por import e export.
- **Um só motor de estilo** (`nodeStyle`): o que o agente vê no screenshot é o que a pessoa vê e o que o código exportado produz.
- **Local primeiro**: só loopback, sem login nesta versão.

| Onde | O quê |
|---|---|
| [`server/`](https://github.com/leonardo-moraes360/paprika/tree/main/server) | Servidor Go: HTTP (Gin), CLI (Cobra), MCP, SQLite |
| [`packages/core`](https://github.com/leonardo-moraes360/paprika/tree/main/packages/core) | Núcleo TypeScript (schema, `applyOps`, histórico, estilos), portado para Go |
| [`apps/web`](https://github.com/leonardo-moraes360/paprika/tree/main/apps/web) | O app: TanStack Start + UI SDK |
| [`crates/`](https://github.com/leonardo-moraes360/paprika/tree/main/crates) | Rust: renderizador WASM do canvas, sidecar da sincronização do time |
| [`apps/site`](https://github.com/leonardo-moraes360/paprika/tree/main/apps/site) | paprikaspice.org |

## Decisões (ADRs)

| # | Decisão |
|---|---|
| 0001 | [Servidor em Go com armazenamento em SQLite](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0001-servidor-go-sqlite.md) |
| 0002 | [Renderizador do canvas em Rust/WASM (WebGPU com fallback para CPU)](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0002-renderizador-canvas-rust-wasm.md) |
| 0003 | [Tailwind CSS na interface do app do canvas](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0003-tailwind-css.md) |
| 0004 | [Sincronização P2P de time (transporte Iroh, CRDT Loro, sidecar em Rust)](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0004-sincronizacao-p2p-de-time.md) |
| 0005 | [Componentes shadcn sobre o tema fechado do Paprika](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0005-shadcn-ui.md) |
| 0006 | [Astro (estático) para o site](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0006-site-astro.md) |
| 0008 | [Abrir o workspace uma página por vez](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0008-snapshot-por-pagina.md) |
| 0009 | [O app web sobre TanStack Start e UI SDK](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0009-app-web-tanstack-ui-sdk.md) |
| 0010 | [Qualquer forma pode ter filhos por meio do contorno do frame](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0010-contorno-do-frame.md) |
| 0011 | [Layout em grid nos frames](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0011-layout-em-grid.md) |
| 0012 | [Renderização no servidor sem Chromium](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0012-render-no-servidor-sem-chromium.md) |
| 0013 | [Nós de sprite para pixel art](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0013-nos-de-sprite.md) |
| 0014 | [Migrações do SQLite com goose](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0014-migracoes-sqlite-goose.md) |
| 0015 | [Controle de acesso, criptografia em repouso e backups criptografados](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0015-acesso-criptografia-backups.md) |
| 0016 | [Texto no servidor além da Inter: fontes sob demanda, shaping em Go](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0016-texto-no-servidor-alem-da-inter.md) |

## Leia mais

- [Arquitetura](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/arquitetura.md)
- [Servidor Go](https://github.com/leonardo-moraes360/paprika/blob/main/server/README.pt-BR.md)
- [Desempenho](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/desempenho.md)
