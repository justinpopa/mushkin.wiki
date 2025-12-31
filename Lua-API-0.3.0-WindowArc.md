# WindowArc

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowArc(name, left, top, right, bottom, x1, y1, x2, y2, penColor, penStyle, penWidth)
```

Draws an arc (portion of an ellipse outline) from start point to end point.
The arc is drawn counter-clockwise from the start point to the end point
along the ellipse defined by the bounding rectangle.

Pen styles: 0=solid, 1=dash, 2=dot, 3=dashdot, 4=dashdotdot

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `left` | number | Bounding rectangle left |
| `top` | number | Bounding rectangle top |
| `right` | number | Bounding rectangle right |
| `bottom` | number | Bounding rectangle bottom |
| `x1` | number | Arc start point X (on or near ellipse) |
| `y1` | number | Arc start point Y |
| `x2` | number | Arc end point X |
| `y2` | number | Arc end point Y |
| `penColor` | number | Line color (BGR format) |
| `penStyle` | number | Line style (0-4) |
| `penWidth` | number | Line width in pixels |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Draw a quarter-circle arc
WindowArc("mywin", 10, 10, 110, 110, 110, 60, 60, 10, 0xFFFFFF, 0, 2)

```

## See Also

[[WindowCircleOp|Lua-API-0.3.0-WindowCircleOp]], [[WindowBezier|Lua-API-0.3.0-WindowBezier]], [[WindowLine|Lua-API-0.3.0-WindowLine]]

---

*Source: `world_miniwindows.cpp` line 969*