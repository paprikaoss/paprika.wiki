🇺🇸 English | [🇧🇷 Português](Primeiros-passos)

# Getting started

You need [Docker](https://docs.docker.com/get-docker/). Paprika runs as one container on port **4777** and keeps your designs in the `paprika-data` volume.

```bash
git clone https://github.com/leonardo-moraes360/paprika.git
cd paprika
docker compose up -d --build   # first build takes a few minutes
```

Open **http://localhost:4777**: the overview lists your workspaces; double-click one to open its canvas.

| Task | Command |
|---|---|
| Stop | `docker compose down` |
| Start again | `docker compose up -d` |
| Update (designs are kept and migrated, with a backup of the database) | `git pull && docker compose up -d --build` |
| Use the published image instead of building | `docker run -d --name paprika -p 127.0.0.1:4777:4777 -v paprika-data:/data ghcr.io/leonardo-moraes360/paprika:<version>` |

Keep host port 4777: the server only accepts that port. Paprika has no login, so it listens only on your own machine.

Prefer not to use Docker? See [running from source](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/development.md#run-from-source). Next: [Agents and MCP](Agents-and-MCP).

## Read more

- [Install with Docker](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/install.md)
- [Docker: import, export, backups, targets, published images](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/docker.md)
