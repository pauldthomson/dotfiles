---
name: excalidraw
description: Create, revise, check and render editable Excalidraw diagrams locally. Use for Excalidraw drawings, Mermaid conversions, or architecture and data-flow diagrams selected by the pr-description skill.
compatibility: Requires Node.js 22+, npx and an installed Chrome, Chromium, Edge or Firefox.
---

# Excalidraw diagrams

Start with the question the diagram should answer. Trace the relevant paths in
the source, configuration or user-provided material. Verify the direction of
each arrow and label what crosses a boundary. Distinguish synchronous calls from
queued work and reads from writes where it matters. Omit unrelated components.
Use a before/after pair only when the contrast explains the change better than
one view. Keep names and positions consistent across the two views.

For scratch work use a private temporary directory outside the checkout. Keep
the input and editable `.excalidraw` scene together. Do not commit generated
files or upload anything just to draw a diagram. The official CLI runs locally
without Excalidraw+ login or a global install.

## Choose one input

- **Architecture or data flow:** use `diagram` with JSON nodes and edges. The
  CLI handles layout, sizing and colours. Use labels, not colour alone, to
  convey meaning. Example `flow.json`:

  ```json
  {
    "direction": "RIGHT",
    "nodes": [
      {"id": "api", "label": "Orders API", "kind": "service"},
      {"id": "orders", "label": "Orders", "kind": "database"},
      {"id": "events", "label": "Order events", "kind": "queue"},
      {"id": "mail", "label": "Email worker", "kind": "service"}
    ],
    "edges": [
      {"from": "api", "to": "orders", "label": "write"},
      {"from": "api", "to": "events", "label": "publish"},
      {"from": "events", "to": "mail", "label": "deliver"}
    ]
  }
  ```

- **Sequence, branching or state transitions:** use Mermaid. For example,
  use `sequenceDiagram` when the order of messages and responses matters.
- **Custom positions:** use `render` with element skeletons (shapes with labels
  and arrows with endpoints). For an existing scene, work on a copy, preserve
  unrelated elements and bindings, and go straight to validation.

Run the matching command from the drawing directory, not all three:

```sh
npx --yes @excalidraw/cli@1.4.0 diagram flow.json --out flow.excalidraw
npx --yes @excalidraw/cli@1.4.0 mermaid flow.mmd --out flow.excalidraw
npx --yes @excalidraw/cli@1.4.0 render elements.json --out flow.excalidraw
```

## Check and render

```sh
npx --yes @excalidraw/cli@1.4.0 check flow.excalidraw --strict
npx --yes @excalidraw/cli@1.4.0 render flow.excalidraw --out flow.png --scale 2
```

Inspect the PNG with the image reader at the intended viewing size. Check
legibility, crossings, clipping and arrow directions against the source.
A clean layout check does not establish that the diagram is accurate. Fix the
input and repeat until both checks pass. Simplify rather than shrink labels.

For standalone drawings, return the editable scene and preview paths. Render
to `--out flow.svg` for a vector export if useful. For PRs, return the validated
preview to `pr-description`; that skill decides whether and where to publish.
