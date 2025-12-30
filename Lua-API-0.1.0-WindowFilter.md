# WindowFilter

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowFilter(name, left, top, right, bottom, operation, options)
```

Applies a pixel filter to a rectangular region.

Filter operations:
1 = Noise (options = amount)
2 = Monochrome (grayscale)
3 = Brightness (options = -100 to 100)
4 = Contrast (options = -100 to 100)
5 = Gamma correction (options = gamma value)
6 = Invert colors
7 = Red channel only
8 = Green channel only
9 = Blue channel only
10 = Average blur (options = radius)
11 = Sharpen
12 = Emboss (options = depth)
13 = Edge detection

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `left` | number | Left coordinate |
| `top` | number | Top coordinate |
| `right` | number | Right coordinate (0 = window width) |
| `bottom` | number | Bottom coordinate (0 = window height) |
| `operation` | number | Filter type (1-27) |
| `options` | number | Filter-specific parameter |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Convert to grayscale
WindowFilter("mywin", 0, 0, 0, 0, 2, 0)

-- Increase brightness by 50
WindowFilter("mywin", 0, 0, 0, 0, 3, 50)

-- Apply blur with radius 3
WindowFilter("mywin", 0, 0, 0, 0, 10, 3)

```

## See Also

[[WindowRectOp|Lua-API-0.1.0-WindowRectOp]], [[WindowDrawImage|Lua-API-0.1.0-WindowDrawImage]]

---

*Source: `world_miniwindows.cpp` line 1978*