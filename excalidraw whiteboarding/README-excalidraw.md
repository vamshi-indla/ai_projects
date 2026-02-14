# Excalidraw — Quick Reference

Purpose
- Concise personal reference for using Excalidraw (web/desktop/lib) for sketches, diagrams, and collaborative whiteboarding.

What is Excalidraw
- A lightweight, hand-drawn-style diagramming tool.
- Open-source, runs in the browser; supports real-time collaboration and embedding.

Key features
- Freehand drawing and shapes with a sketchy look.
- Text, arrows, connectors, images, and grouping.
- Real-time collaboration (shared rooms).
- Export PNG/SVG/JSON and embedable canvas.
- Local-first: can save to local files or sync with services.

Getting started
- Web: https://excalidraw.com — no install, immediate use.
- Desktop: Electron builds available on releases pages for offline use.
- Self-host: Clone the repo and run with Node.js for a private instance.

Basic workflow
- Create shapes with toolbar (rectangle, ellipse, diamond, arrow, line).
- Add text: double-click or use text tool.
- Select/move: use the select tool, drag to move or resize.
- Group/Ungroup: select multiple elements → right-click or use menu.
- Layers: use z-order controls (bring forward/back).

Tools & toolbar overview
- Select (V) — select/move/transform elements.
- Draw (D) — freehand pen.
- Shape tools — rectangle, ellipse, diamond, arrow, line.
- Text (T) — add editable text.
- Image — insert images via drag/drop or file dialog.
- Eraser — erase strokes or elements.
- Color & stroke settings — fill, stroke, opacity.
- Grid & snap — toggle grid for alignment.


Collaboration & sharing
- Share live link for real-time collaboration.
- Export/import scene as JSON to continue editing later or to version control.
- Use anonymous rooms or authenticated self-host for controlled access.

Exporting & embedding
- Export PNG, SVG, or copy SVG for embedding.
- Export JSON to preserve editable state.
- Embed via iframe or integrate with the Excalidraw React component for richer integration.

Integrations & advanced usage
- @excalidraw/excalidraw React component for embedding in apps.
- Save/load scenes programmatically via JSON APIs.
- Use server-side or local persistence with file sync or custom backends.
- Plugins and extensions: check community projects for extra tools.

Tips & best practices
- Use JSON export to keep editable source alongside PNG/SVG for reproducibility.
- Keep elements grouped and named in larger diagrams.
- Use grids and snap for alignment in technical diagrams.
- Export SVG when you need vector editing post-export.

Resources
- Official site: https://excalidraw.com
- GitHub repo: https://github.com/excalidraw/excalidraw
- React integration: search for @excalidraw/excalidraw on npm
- Community examples and templates: check repo and community forums

Quick checklist before finalizing a diagram
- Save/export JSON for future edits
- Export PNG/SVG for distribution
- Clean up unused layers/elements
- Test shared link and permissions

(End of README)
