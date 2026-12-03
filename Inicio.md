[🇺🇸 English](Home) | 🇧🇷 Português

# Paprika

**Uma ferramenta de design em que você e seu agente de IA desenham juntos.** Você abre um canvas no navegador; seu agente (Claude Code ou qualquer agente que fale [MCP](https://modelcontextprotocol.io)) ganha ferramentas para criar telas, componentes e diagramas nesse mesmo canvas. Tudo roda no seu computador: sem conta, sem limite de uso, sem nuvem guardando seus designs.

Esta wiki é um mapa. A fonte da verdade é a documentação do repositório ([`docs/pt-BR`](https://github.com/leonardo-moraes360/paprika/tree/main/docs/pt-BR)) e o site [paprikaspice.org/docs](https://paprikaspice.org/docs/); cada página aqui resume um assunto e aponta para ela.

## Comece em três passos

```bash
git clone https://github.com/leonardo-moraes360/paprika.git
cd paprika
docker compose up -d --build
claude mcp add --transport http paprika http://localhost:4777/mcp
```

Abra **http://localhost:4777** e peça ao seu agente: *"Use o Paprika para desenhar uma tela de cadastro para o app de uma cafeteria."*

## Páginas

| Se você quer… | Página |
|---|---|
| Instalar, atualizar, parar e iniciar | [Primeiros passos](Primeiros-passos) |
| Conectar um agente e conhecer as ferramentas MCP | [Agentes e MCP](Agentes-e-MCP) |
| Aprender o canvas, atalhos e pixel art | [Usando o canvas](Usando-o-canvas) |
| Trabalhar com outras pessoas sem servidor | [Trabalho em time](Trabalho-em-time) |
| Entender como é construído e por quê | [Arquitetura](Arquitetura) |
| Rodar a partir do código e enviar um PR | [Contribuindo](Contribuindo) |
| Saber como saem versões e imagens | [Lançamentos](Lancamentos) |
| Resolver um problema comum | [Perguntas frequentes](Perguntas-frequentes) |

## Links

- [README](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/README.md) · [Changelog](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/CHANGELOG.md) · [Backlog](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/backlog.md)
- [Releases](https://github.com/leonardo-moraes360/paprika/releases) · [Segurança](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/SECURITY.md) · [Código de Conduta](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/CODE_OF_CONDUCT.md)
