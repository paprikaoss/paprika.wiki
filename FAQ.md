🇺🇸 English | [🇧🇷 Português](Perguntas-frequentes)

# FAQ and troubleshooting

**The agent does not see the Paprika tools.** Check that `http://localhost:4777/api/workspaces` answers, then restart the agent or open a new session: most agents only load MCP servers at start.

**Can I use another port?** Keep host port 4777: the server only accepts that port (Host/Origin checks).

**Is there a login? Can I put it on a server?** No login in this version. It listens only on `localhost`; don't expose it to a network you don't trust. Access control is planned ([ADR 0015](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0015-access-encryption-backups.md)).

**`import_image` / `import_sprite` says the path is not allowed.** In Docker the server does not see your files. Put them in the `import/` folder next to `compose.yaml` (mounted as `/import`) and use `/import/<file>`; or send a data URL ([details](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/docker.md#import-export-and-stdio)).

**Where are my designs? How do I back them up?** In the `paprika-data` Docker volume (a SQLite database). `paprika export` writes a `.paprika.json` you can keep in git; `paprika import` brings it back ([Docker](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/docker.md)).

**Do screenshots need a browser?** No: the image includes Paprika's own renderer.

**The canvas looks different on the GPU renderer.** Switch the renderer (DOM, WASM CPU, WASM GPU) in the canvas and open an issue with both screenshots ([Using the canvas](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/canvas.md)).

**Found a security problem?** Report it privately as in [SECURITY.md](https://github.com/leonardo-moraes360/paprika/blob/main/SECURITY.md).
