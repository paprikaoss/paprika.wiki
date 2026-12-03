[🇺🇸 English](Getting-started) | 🇧🇷 Português

# Primeiros passos

Você precisa do [Docker](https://docs.docker.com/get-docker/). O Paprika roda como um contêiner na porta **4777** e guarda seus designs no volume `paprika-data`.

```bash
git clone https://github.com/leonardo-moraes360/paprika.git
cd paprika
docker compose up -d --build   # o primeiro build leva alguns minutos
```

Abra **http://localhost:4777**: a visão geral lista seus workspaces; dê dois cliques em um para abrir o canvas.

| Tarefa | Comando |
|---|---|
| Parar | `docker compose down` |
| Iniciar de novo | `docker compose up -d` |
| Atualizar (os designs ficam e são migrados, com backup do banco) | `git pull && docker compose up -d --build` |
| Usar a imagem publicada em vez de construir | `docker run -d --name paprika -p 127.0.0.1:4777:4777 -v paprika-data:/data ghcr.io/leonardo-moraes360/paprika:<versão>` |

Mantenha a porta 4777 no host: o servidor só aceita essa porta. O Paprika não tem login, então escuta só na sua máquina.

Prefere não usar Docker? Veja [rodar a partir do código](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/desenvolvimento.md). Próximo: [Agentes e MCP](Agentes-e-MCP).

## Leia mais

- [Instalar com Docker](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/instalar.md)
- [Docker: importar, exportar, backups, alvos, imagens publicadas](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/docker.md)
