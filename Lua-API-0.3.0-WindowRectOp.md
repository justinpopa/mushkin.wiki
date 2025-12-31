# WindowRectOp

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowRectOp(name, action, left, top, right, bottom, penColor, brushColor)
```

Draws rectangles with various operations.

Action codes:
1 = Frame rectangle (outline only)
2 = Fill rectangle (solid)
3 = Invert colors in rectangle
4 = 3D raised rectangle
5 = 3D sunken rectangle
6 = Flood fill from point

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `action` | number | Drawing operation (1-6) |
| `left` | number | Left coordinate |
| `top` | number | Top coordinate |
| `right` | number | Right coordinate |
| `bottom` | number | Bottom coordinate |
| `penColor` | number | Outline color (BGR format) |
| `brushColor` | number | Fill color (BGR format, optional) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Draw a red filled rectangle
WindowRectOp("mywin", 2, 10, 10, 100, 50, 0x0000FF, 0x0000FF)

-- Draw a blue frame
WindowRectOp("mywin", 1, 10, 10, 100, 50, 0xFF0000, 0)

-- Draw 3D raised button
WindowRectOp("mywin", 4, 10, 10, 100, 30, 0xC0C0C0, 0xC0C0C0)

```

## See Also

[[WindowCircleOp|Lua-API-0.3.0-WindowCircleOp]], [[WindowLine|Lua-API-0.3.0-WindowLine]], [[WindowGradient|Lua-API-0.3.0-WindowGradient]]

---

*Source: `world_miniwindows.cpp` line 570*