🇺🇸 English | [🇧🇷 Português](Contribuindo)

# Contributing

Ideas, bug reports and pull requests are welcome. Everyone taking part follows the [Code of Conduct](https://github.com/leonardo-moraes360/paprika/blob/main/CODE_OF_CONDUCT.md); security problems go [privately](https://github.com/leonardo-moraes360/paprika/blob/main/SECURITY.md), not in an issue.

## Set up

Node.js 22+, pnpm 10+, Go 1.26+, Rust stable with `wasm32-unknown-unknown`.

```bash
pnpm install
pnpm --filter @paprika/e2e exec playwright install chromium
pnpm check        # build + typecheck + unit, Go, API and E2E suites
```

## Rules that matter most

- Every document change goes through `applyOps`; a change to `packages/core` needs the same change in Go (`server/internal/core`) and regenerated fixtures (`pnpm go:golden`).
- **Design first**: interface changes are drawn in a local Paprika over MCP before they are built; the PR carries screenshots of the frames.
- A new MCP tool needs its contract, handler, Go test, an API scenario and a row in both MCP tables.
- Docs in English (`docs/en-US`) with the pt-BR mirror (`docs/pt-BR`) in the same PR.
- CI runs only on pull requests and picks the jobs the change needs; the `CI OK` check is the gate.

[`AGENTS.md`](https://github.com/leonardo-moraes360/paprika/blob/main/AGENTS.md) holds the map and the hard rules, for humans and agents alike.

## Read more

- [CONTRIBUTING.md](https://github.com/leonardo-moraes360/paprika/blob/main/CONTRIBUTING.md)
- [Development](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/development.md) · [CI](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/ci.md) · [Performance](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/performance.md)
- [Agent sessions](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/agent-sessions.md) · [Agent feedback log](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/agent-feedback.md)
- [Backlog](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/backlog.md)
