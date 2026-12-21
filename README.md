# Better Mind Map Step

An Obsidian plugin that renders a note as an interactive mind map: clean right-angle bracket lines, three node styles (root / branch / leaf), collapsible branches and drag-to-reparent editing.

Local fork of [Better Mind Map](https://github.com/linem-davton) (by Utkarsh Raj), with a step-edge layout and editing improvements.

## Features

- Right-angle bracket layout (left-to-right or top-to-bottom), no lines crossing over nodes
- Node styles: green capsule root, white card branches, plain-text leaves
- Double-click a node to collapse / expand its children
- Drag a node onto another node to change its parent in the Markdown note; invalid drops snap back
- Edge style button cycles rounded / step / curve / straight lines
- Buttons and spacing sliders in Chinese (横向布局 / 纵向布局, 全部展开 / 全部折叠, 连线样式, 层级间距, 节点间距)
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
