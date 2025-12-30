# WindowCircleOp

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowCircleOp(name, action, left, top, right, bottom, penColor, penStyle, penWidth, brushColor, brushStyle, extra1, extra2, extra3, extra4)
```

Draws circles, ellipses, and rounded rectangles with various styles.

Action codes:
1 = Ellipse (outline)
2 = Filled ellipse
3 = Pie slice (arc with lines to center)
4 = Chord (arc with straight line connecting ends)
5 = Rounded rectangle

Pen styles: 0=solid, 1=dash, 2=dot, 3=dashdot, 4=dashdotdot
Brush styles: 0=solid, 1=null (transparent)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `action` | number | Drawing operation (1-5) |
| `left` | number | Bounding rectangle left |
| `top` | number | Bounding rectangle top |
| `right` | number | Bounding rectangle right |
| `bottom` | number | Bounding rectangle bottom |
| `penColor` | number | Outline color (BGR) |
| `penStyle` | number | Line style (0-4) |
| `penWidth` | number | Line width in pixels |
| `brushColor` | number | Fill color (BGR) |
| `brushStyle` | number | Fill style (0-1) |
| `extra1` | number | Start angle (pie/chord) or corner width (rounded rect) |
| `extra2` | number | End angle (pie/chord) or corner height (rounded rect) |
| `extra3` | number | Reserved |
| `extra4` | number | Reserved |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Draw a filled blue circle
WindowCircleOp("mywin", 2, 10, 10, 110, 110, 0xFF0000, 0, 2, 0xFF0000, 0)

-- Draw an outlined ellipse
WindowCircleOp("mywin", 1, 10, 10, 200, 100, 0x00FF00, 0, 1, 0, 1)

-- Rounded rectangle with 10x10 corners
WindowCircleOp("mywin", 5, 10, 10, 100, 50, 0, 0, 1, 0xC0C0C0, 0, 10, 10)

```

## See Also

[[WindowRectOp|Lua-API-0.1.0-WindowRectOp]], [[WindowLine|Lua-API-0.1.0-WindowLine]], [[WindowArc|Lua-API-0.1.0-WindowArc]]

---

*Source: `world_miniwindows.cpp` line 632*