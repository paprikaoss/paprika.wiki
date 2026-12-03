[🇺🇸 English](FAQ) | 🇧🇷 Português

# Perguntas frequentes

**O agente não vê as ferramentas do Paprika.** Confira se `http://localhost:4777/api/workspaces` responde e reinicie o agente ou abra uma sessão nova: a maioria só carrega servidores MCP ao iniciar.

**Posso usar outra porta?** Mantenha a porta 4777 no host: o servidor só aceita essa porta (checagem de Host/Origin).

**Tem login? Posso colocar num servidor?** Sem login nesta versão. Ele escuta só em `localhost`; não exponha a uma rede em que você não confia. Controle de acesso está planejado ([ADR 0015](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0015-acesso-criptografia-backups.md)).

**`import_image` / `import_sprite` diz que o caminho não é permitido.** No Docker o servidor não enxerga seus arquivos. Coloque-os na pasta `import/` ao lado do `compose.yaml` (montada como `/import`) e use `/import/<arquivo>`; ou envie uma data URL ([detalhes](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/docker.md)).

**Onde ficam meus designs? Como faço backup?** No volume Docker `paprika-data` (um banco SQLite). `paprika export` grava um `.paprika.json` que você pode guardar no git; `paprika import` o traz de volta ([Docker](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/docker.md)).

**Screenshots precisam de navegador?** Não: a imagem já inclui o renderizador do próprio Paprika.

**O canvas fica diferente no renderizador de GPU.** Troque o renderizador (DOM, WASM CPU, WASM GPU) no canvas e abra uma issue com os dois screenshots ([Usando o canvas](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/canvas.md)).

**Achou um problema de segurança?** Relate em privado, como no [SECURITY](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/SECURITY.md).
