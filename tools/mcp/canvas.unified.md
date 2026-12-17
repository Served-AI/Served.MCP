---
type: mcp-tool
name: Canvas
version: 2026.12.17.2
domain: canvas
tags: [mcp, canvas, tavle, board, notes, nodes, edges]
description: The boards (tavler) on the Notes page — list, read, create and draw boxes and lines in one call.
---

# Canvas MCP Tools — tavler

The boards on the Notes page (`/{tenant}/{workspace}/canvas/canvas/{id}`). The hosted MCP (`app.served.dk/api/mcp/sse`) has them as
`list_canvases`, `get_canvas`, `create_canvas` and `draw_on_canvas`; Served's own sessions as `List_Canvases`, `Get_Canvas`,
`Create_Canvas` and `Draw_On_Canvas` (ToolCategory.Pages). One implementation: `Served/Services/Core/AiAssistant/Tools/CanvasTool.cs`;
the descriptions an agent reads are `Served/Services/Core/Documents/CanvasGuides.cs`.

Everyone with the board open sees every change as it is made (CanvasHub, `CanvasChanged`).

---

## list_canvases (read-only)

| Name | Type | Required | Description |
|------|------|----------|-------------|
| workspace | string | No | Slug, name or id; left out, every workspace of the organisation |

Returns `canvases` (id, url, name, workspace, boxes, lines, updated) and `workspaces` (id, slug, name).

## get_canvas (read-only)

| Name | Type | Required | Description |
|------|------|----------|-------------|
| canvas_id | string | Yes | The board's id or URL |

Returns every box (id, kind, text, x, y, width, height, color) and line (id, from, to, label).

## create_canvas

| Name | Type | Required | Description |
|------|------|----------|-------------|
| name | string | Yes | The board's name |
| workspace | string | No | Slug, name or id; left out, the organisation's first workspace |
| description | string | No | A line about the board |
| personal | bool | No | true: only the person sees it (default false) |
| boxes | array | No | Boxes to draw at once (below) |
| lines | array | No | Lines between them, by key |

## draw_on_canvas

| Name | Type | Required | Description |
|------|------|----------|-------------|
| canvas_id | string | Yes | The board's id or URL |
| boxes | array | No | Boxes to add |
| lines | array | No | Lines to add: from/to are keys from this call or box ids on the board |
| changes | array | No | `{"id", x, y, width, height, text, color}` for boxes already there |
| remove | string[] | No | Box or line ids; a box takes its lines with it |
| pace_ms | int | No | 0-2000: a pause between each new box and line, so people watching see it grow (30 s at most) |

Everything is checked before anything is written.

### A box

```json
{"key": "a", "kind": "sticky", "text": "markdown", "x": 0, "y": 0, "width": 180, "height": 180, "color": "yellow"}
```

- `kind`: card (default), text, sticky, rectangle, circle, frame (`text` is its label; boxes inside it belong to it), link (`text` is the URL)
- `kind: "block"` places a block as the board's own: `"app": 174` (an app id from `list_blocks` or `create_app`) or `"template": "whiteboard"`
  (served-whiteboard, served-data-table, served-graph, served-org-chart, served-roster, served-habit-tracker, served-instagram). The answer
  gives its `block_id` for `update_block_instance`. When one can't be placed, nothing is drawn.
- `color`: red, orange, yellow, green, cyan, purple, 1-6 or #rrggbb
- Without x and y a box goes in a row (four to a row) below what is on the board; without a size it gets its kind's

### A line

```json
{"from": "a", "to": "b", "label": "leads to", "color": "green", "from_side": "right", "to_side": "left", "arrow": true}
```

Sides left out: the sides facing each other.

## Example — a board in one call

```
create_canvas(
  name: "Sprint 42",
  workspace: "aalborg",
  boxes: [
    {"key": "goal", "kind": "circle", "text": "Release", "color": "green", "x": 600, "y": 0},
    {"key": "t1", "kind": "sticky", "text": "Login"},
    {"key": "t2", "kind": "sticky", "text": "Betaling"}
  ],
  lines: [{"from": "t1", "to": "goal"}, {"from": "t2", "to": "goal"}]
)
```

---

*Last Updated: 2026-12-17 — the old GetCanvasList/CreateCanvas/AddCanvasNode/SaveContextToCanvas entries were never built.*
