# WindowGradient

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowGradient(name, left, top, right, bottom, color1, color2, mode)
```

Fills a rectangle with a smooth gradient between two colors.

Gradient modes:
1 = Horizontal (left to right)
2 = Vertical (top to bottom)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `left` | number | Left coordinate |
| `top` | number | Top coordinate |
| `right` | number | Right coordinate |
| `bottom` | number | Bottom coordinate |
| `color1` | number | Start color (BGR format) |
| `color2` | number | End color (BGR format) |
| `mode` | number | Gradient direction (1=horizontal, 2=vertical) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Horizontal gradient from blue to red
WindowGradient("mywin", 0, 0, 200, 100, 0xFF0000, 0x0000FF, 1)

-- Vertical gradient from black to white
WindowGradient("mywin", 0, 0, 200, 100, 0x000000, 0xFFFFFF, 2)

```

## See Also

[[WindowRectOp|Lua-API-0.1.0-WindowRectOp]], [[WindowCircleOp|Lua-API-0.1.0-WindowCircleOp]]

---

*Source: `world_miniwindows.cpp` line 826*