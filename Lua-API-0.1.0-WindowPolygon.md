# WindowPolygon

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowPolygon(name, points, penColor, penStyle, penWidth, brushColor, brushStyle, close, winding)
```

Draws a polygon from a series of points.

Points are specified as comma-separated coordinate pairs: "x1,y1,x2,y2,..."
Pen styles: 0=solid, 1=dash, 2=dot, 3=dashdot, 4=dashdotdot
Brush styles: 0=solid, 1=null (no fill)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `points` | string | Comma-separated X,Y coordinate pairs |
| `penColor` | number | Outline color (BGR) |
| `penStyle` | number | Line style (0-4) |
| `penWidth` | number | Line width in pixels |
| `brushColor` | number | Fill color (BGR) |
| `brushStyle` | number | Fill style (0-1) |
| `close` | boolean | true to connect last point to first |
| `winding` | boolean | true for winding fill, false for alternate fill |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Draw a triangle
WindowPolygon("mywin", "50,10,10,90,90,90", 0xFFFFFF, 0, 1, 0x00FF00, 0, true, false)

-- Draw an open polyline (not closed)
WindowPolygon("mywin", "0,0,50,50,100,0", 0xFFFFFF, 0, 2, 0, 1, false, false)

```

## See Also

[[WindowLine|Lua-API-0.1.0-WindowLine]], [[WindowBezier|Lua-API-0.1.0-WindowBezier]], [[WindowRectOp|Lua-API-0.1.0-WindowRectOp]]

---

*Source: `world_miniwindows.cpp` line 765*