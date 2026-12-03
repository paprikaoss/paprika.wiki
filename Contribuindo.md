[🇺🇸 English](Contributing) | 🇧🇷 Português

# Contribuindo

Ideias, relatos de bugs e pull requests são bem-vindos. Todos seguem o [Código de Conduta](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/CODE_OF_CONDUCT.md); problemas de segurança vão [em privado](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/SECURITY.md), não numa issue.

## Preparar

Node.js 22+, pnpm 10+, Go 1.26+, Rust estável com `wasm32-unknown-unknown`.

```bash
pnpm install
pnpm --filter @paprika/e2e exec playwright install chromium
pnpm check        # build + typecheck + suítes unitária, Go, API e E2E
```

## Regras que mais importam

- Toda mudança no documento passa por `applyOps`; mudar `packages/core` exige a mesma mudança no Go (`server/internal/core`) e fixtures regeneradas (`pnpm go:golden`).
- **Desenhar antes**: mudanças de interface são desenhadas num Paprika local pelo MCP antes de construir; o PR leva screenshots dos frames.
- Uma ferramenta MCP nova precisa do contrato, handler, teste Go, um cenário de API e uma linha nas duas tabelas do MCP.
- Docs em inglês (`docs/en-US`) com o espelho pt-BR (`docs/pt-BR`) no mesmo PR.
- A CI roda só em pull requests e escolhe os jobs que a mudança pede; o check `CI OK` é o portão.

O [`AGENTS.md`](https://github.com/leonardo-moraes360/paprika/blob/main/AGENTS.md) tem o mapa e as regras duras, para pessoas e agentes.

## Leia mais

- [CONTRIBUTING (pt-BR)](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/CONTRIBUTING.md)
- [Desenvolvimento](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/desenvolvimento.md) · [CI](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/ci.md) · [Desempenho](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/desempenho.md)
- [Sessões de agentes](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/sessoes-agentes.md) · [Feedback de agentes](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/feedback-agentes.md)
- [Backlog](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/backlog.md)
