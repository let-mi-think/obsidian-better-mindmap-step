# Better Mind Map Step

An Obsidian plugin that renders a note as an interactive mind map: clean right-angle bracket lines, three node styles (root / branch / leaf), collapsible branches and drag-to-reparent editing.

Local fork of [Better Mind Map](https://github.com/linem-davton) (by Utkarsh Raj), with a step-edge layout and editing improvements.

## Features

- Right-angle bracket layout (left-to-right or top-to-bottom), no lines crossing over nodes
- Each sibling subtree keeps its own vertical band, so a node's children never rise up beside the previous sibling and levels stay visually distinct
- Node styles: green capsule root, white card branches, plain-text leaves
- Double-click a node to edit it in place; Enter commits and creates a sibling, Tab commits and creates a child, Shift+Enter inserts a space, Esc cancels
- Click a node, then: Enter adds a sibling, Tab adds a child, Shift+Enter adds a note node, Space toggles collapse, Backspace / Delete removes it, Ctrl+Z / Ctrl+Shift+Z undo / redo
- Right-click a node for a menu: edit, add sibling / child / note, jump to the line in the note, delete
- Drag a sibling node above or below another sibling to reorder it in the note (its subtree moves with it); while dragging the node detaches from its line, and the line re-attaches with a drop indicator only over a valid slot — dropping elsewhere puts it back where it was
- Drag a node onto another node to change its parent in the Markdown note; a live hint shows the target and the move is confirmed before applying
- Edge style button cycles rounded / step / curve / straight lines
- Buttons and spacing sliders in Chinese (纵向布局 / 全部展开 / 全部折叠 / 连线 / 切到文档, 层级间距, 节点间距)
- Zoom panel (bottom-right): current zoom percentage (click to reset to 100%), alignment toggle (居中: children spread above and below the parent / 首节点: parent aligns with its first child and siblings stack downward) and jump back to the root node
- Collapse / expand / layout switches re-center the canvas, and expanding focuses the first child node; collapsing keeps the expanded view readable (never zooms out below 80% to fit everything)
- Remembers the canvas viewport per note, restored when you reopen the mind map
- Zoom out without a practical lower limit

## Installation

### Manual

1. Download `main.js`, `manifest.json` and `styles.css` from the latest release.
2. Put them in `<your vault>/.obsidian/plugins/better-mindmap-step/`.
3. Enable **Better Mind Map Step** in Settings → Community plugins.

### BRAT

Add the repository `let-mi-think/obsidian-better-mindmap-step` in the BRAT plugin.

## Usage

Open a Markdown note, run the command **Open mind map**. Headings (H1–H6) and nested list items become nodes; the note title is the root.

## License

MIT. See [LICENSE](LICENSE). Original plugin © Utkarsh Raj.
