🇺🇸 English | [🇧🇷 Português](Inicio)

# Paprika

**A design tool where you and your AI agent draw together.** You open a canvas in the browser; your agent (Claude Code or any agent that speaks [MCP](https://modelcontextprotocol.io)) gets tools to create screens, components and diagrams on that same canvas. Everything runs on your own computer: no account, no usage limit, no cloud holding your designs.

This wiki is a map. The source of truth is the documentation in the repository ([`docs/en-US`](https://github.com/leonardo-moraes360/paprika/tree/main/docs/en-US)) and on [paprikaspice.org/docs](https://paprikaspice.org/docs/); each page here summarizes a topic and links to it.

## Start in three steps

```bash
git clone https://github.com/leonardo-moraes360/paprika.git
cd paprika
docker compose up -d --build
claude mcp add --transport http paprika http://localhost:4777/mcp
```

Open **http://localhost:4777** and ask your agent: *"Use Paprika to design a sign-up screen for a coffee shop app."*

## Pages

| If you want to… | Page |
|---|---|
| Install, update, stop and start | [Getting started](Getting-started) |
| Connect an agent and learn the MCP tools | [Agents and MCP](Agents-and-MCP) |
| Learn the canvas, shortcuts, pixel art | [Using the canvas](Using-the-canvas) |
| Work with other people without a server | [Team sync](Team-sync) |
| Understand how it is built and why | [Architecture](Architecture) |
| Build from source and send a pull request | [Contributing](Contributing) |
| Know how versions and images are released | [Releases](Releases) |
| Fix a common problem | [FAQ and troubleshooting](FAQ) |

## Links

- [README](https://github.com/leonardo-moraes360/paprika/blob/main/README.md) · [Changelog](https://github.com/leonardo-moraes360/paprika/blob/main/CHANGELOG.md) · [Backlog](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/backlog.md)
- [Releases](https://github.com/leonardo-moraes360/paprika/releases) · [Security policy](https://github.com/leonardo-moraes360/paprika/blob/main/SECURITY.md) · [Code of Conduct](https://github.com/leonardo-moraes360/paprika/blob/main/CODE_OF_CONDUCT.md)
