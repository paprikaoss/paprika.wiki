[🇺🇸 English](Agents-and-MCP) | 🇧🇷 Português

# Agentes e MCP

O Paprika fala [MCP](https://modelcontextprotocol.io) por HTTP em **http://localhost:4777/mcp** (e por stdio com `paprika mcp`).

```bash
claude mcp add --transport http paprika http://localhost:4777/mcp
```

Outros agentes: adicione um servidor MCP do tipo "HTTP" (ou "streamable HTTP") com esse endereço. O README tem um [prompt para o agente fazer toda a configuração](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/README.md).

## Como um agente trabalha com ele

1. `get_design_guide` primeiro: modelo de nós, campos aceitos, fluxo recomendado (`language: "pt-BR"` para português).
2. `get_document_outline` / `find_nodes` para ler; `create_nodes`, `update_nodes`, `apply_ops` para escrever. Cada escrita é uma transação e um passo de desfazer, compartilhado com a pessoa.
3. `render_screenshot` e `lint_design` (contraste, texto que não cabe, tokens faltando) para conferir o próprio trabalho antes de dizer que terminou.
4. `export_code` / `export_image` para entregar HTML, React, SVG ou imagens.

## Grupos de ferramentas

| Grupo | Exemplos |
|---|---|
| Ler | `get_document_outline`, `get_nodes`, `find_nodes`, `get_bounds` |
| Desenhar e editar | `create_nodes`, `update_nodes`, `move_nodes`, `duplicate_nodes`, `align_nodes` |
| Vetor | `path_info`, `edit_path`, `combine_paths`, `create_shape_path`, `outline_stroke` |
| Diagramas | `draw_diagram` |
| Componentes e tokens | `create_component`, `create_instance`, `set_tokens`, `propose_tokens` |
| Workspaces | `list_workspaces`, `open_workspace`, `create_workspace`, `set_workspace_cover` |
| Pinos (pedidos que a pessoa deixa no canvas) | `list_pins`, `claim_pin`, `reply_pin`, `resolve_pin`, `wait_for_pins` |
| Conferir e exportar | `render_screenshot`, `lint_design`, `export_image`, `export_code` |
| Importar | `import_svg`, `import_html`, `import_image`, `import_sprite` |
| Pixel art | `create_sprite`, `paint_pixels`, `get_pixels`, `set_palette`, `edit_frames` |
| Histórico | `undo`, `redo`, `get_history` |

A tabela completa, com todos os parâmetros, e o formato do documento estão em [Agentes e MCP](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/mcp.md).

## Leia mais

- [Conectar seu agente](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/conectar-agente.md)
- [Agentes e MCP: todas as ferramentas e o formato do arquivo](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/mcp.md)
- [Barramento de agentes](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/barramento-agentes.md)
- [Folhas de design](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/folhas-de-design.md) · [Verificação visual](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/verificacao-visual.md)
