🇺🇸 English | [🇧🇷 Português](Agentes-e-MCP)

# Agents and MCP

Paprika speaks [MCP](https://modelcontextprotocol.io) over HTTP at **http://localhost:4777/mcp** (and over stdio with `paprika mcp`).

```bash
claude mcp add --transport http paprika http://localhost:4777/mcp
```

Other agents: add an MCP server of type "HTTP" (or "streamable HTTP") with that address. The README has a [prompt that lets the agent set everything up](https://github.com/leonardo-moraes360/paprika/blob/main/README.md#or-let-your-agent-set-it-up).

## How an agent works with it

1. `get_design_guide` first: node model, accepted fields, recommended workflow (`language: "pt-BR"` for Portuguese).
2. `get_document_outline` / `find_nodes` to read; `create_nodes`, `update_nodes`, `apply_ops` to write. Every write is one transaction and one undo step, shared with the human.
3. `render_screenshot` and `lint_design` (contrast, overflowing text, missing tokens) to check its own work before saying it is done.
4. `export_code` / `export_image` to hand off HTML, React, SVG or images.

## Tool groups

| Group | Examples |
|---|---|
| Read | `get_document_outline`, `get_nodes`, `find_nodes`, `get_bounds` |
| Draw and edit | `create_nodes`, `update_nodes`, `move_nodes`, `duplicate_nodes`, `align_nodes` |
| Vector | `path_info`, `edit_path`, `combine_paths`, `create_shape_path`, `outline_stroke` |
| Diagrams | `draw_diagram` |
| Components and tokens | `create_component`, `create_instance`, `set_tokens`, `propose_tokens` |
| Workspaces | `list_workspaces`, `open_workspace`, `create_workspace`, `set_workspace_cover` |
| Pins (requests the human leaves on the canvas) | `list_pins`, `claim_pin`, `reply_pin`, `resolve_pin`, `wait_for_pins` |
| Check and export | `render_screenshot`, `lint_design`, `export_image`, `export_code` |
| Import | `import_svg`, `import_html`, `import_image`, `import_sprite` |
| Pixel art | `create_sprite`, `paint_pixels`, `get_pixels`, `set_palette`, `edit_frames` |
| History | `undo`, `redo`, `get_history` |

The full table, with every parameter, and the document format are in [Agents and MCP](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/mcp.md).

## Read more

- [Connect your agent](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/connect-agent.md)
- [Agents and MCP: every tool and the file format](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/mcp.md)
- [Agent bus (several vendors on one task)](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/agent-bus.md)
- [Design boards](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/design-boards.md) · [Visual verification](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/visual-verification.md)
