# WindowLine

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowLine(name, x1, y1, x2, y2, penColor, penStyle, penWidth)
```

Draws a line between two points.

Pen styles: 0=solid, 1=dash, 2=dot, 3=dashdot, 4=dashdotdot

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `x1` | number | Start X coordinate |
| `y1` | number | Start Y coordinate |
| `x2` | number | End X coordinate |
| `y2` | number | End Y coordinate |
| `penColor` | number | Line color (BGR format) |
| `penStyle` | number | Line style (0-4) |
| `penWidth` | number | Line width in pixels |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Draw a red diagonal line
WindowLine("mywin", 0, 0, 100, 100, 0x0000FF, 0, 2)

-- Draw a dashed horizontal line
WindowLine("mywin", 10, 50, 190, 50, 0xFFFFFF, 1, 1)

```

## See Also

[[WindowPolygon|Lua-API-0.3.0-WindowPolygon]], [[WindowBezier|Lua-API-0.3.0-WindowBezier]], [[WindowArc|Lua-API-0.3.0-WindowArc]]

---

*Source: `world_miniwindows.cpp` line 712*