🇺🇸 English | [🇧🇷 Português](Usando-o-canvas)

# Using the canvas

- **Workspaces**: the overview at `http://localhost:4777` lists them, each with pages and a cover. A double click opens the canvas at `/w/<id>`.
- **Draw**: frames, shapes, text, images and vector paths with the pen; auto layout and grid layout on frames.
- **Reuse**: components and instances, design tokens with light and dark themes.
- **Diagrams**: boxes, decisions, sticky notes and arrows that follow the shapes.
- **Paste** SVG or HTML from anywhere and get editable layers.
- **Pixel art**: sprite nodes with layers, frames, palette and a pixel editing mode; `.ase`/`.aseprite` files can be dropped on the canvas.
- **Agents on the canvas**: each connected agent has its own cursor, name and color; press `I` to leave a pin for the AI.
- **Undo per author**: `Ctrl+Z` undoes your own last step; the History panel undoes any step, yours or an agent's.

Common shortcuts: `V` select, `F` frame, `R` rectangle, `O` ellipse, `T` text, `P` pen, `I` pin for the AI, `Alt` (hover) measure.

The renderer can be DOM, WASM on the CPU or WASM on the GPU; see the guide for when each is used.

## Read more

- [Using the canvas: every tool and shortcut](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/canvas.md)
