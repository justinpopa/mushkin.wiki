# WindowBezier

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowBezier(name, points, penColor, penStyle, penWidth)
```

Draws a Bezier curve through the specified control points.
Points must be specified as (3n+1) points where n is the number of
cubic Bezier segments. Each segment uses 4 points: start, control1,
control2, end (with end being the start of the next segment).

Pen styles: 0=solid, 1=dash, 2=dot, 3=dashdot, 4=dashdotdot

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `points` | string | Comma-separated X,Y coordinate pairs |
| `penColor` | number | Line color (BGR format) |
| `penStyle` | number | Line style (0-4) |
| `penWidth` | number | Line width in pixels |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Draw a simple Bezier curve (1 segment = 4 points)
WindowBezier("mywin", "10,50,30,10,70,90,90,50", 0xFFFFFF, 0, 2)

-- Draw a compound curve (2 segments = 7 points)
WindowBezier("mywin", "0,50,25,0,50,0,75,50,100,100,125,100,150,50", 0x00FF00, 0, 1)

```

## See Also

[[WindowLine|Lua-API-0.1.0-WindowLine]], [[WindowPolygon|Lua-API-0.1.0-WindowPolygon]], [[WindowArc|Lua-API-0.1.0-WindowArc]]

---

*Source: `world_miniwindows.cpp` line 1030*