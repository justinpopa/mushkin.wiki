# WindowGetPixel

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowGetPixel(name, x, y)
```

Gets the color of a single pixel.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `x` | number | X coordinate |
| `y` | number | Y coordinate |

## Returns

**number**: Pixel color (BGR format), or 0 if window doesn't exist

## Example

```lua
-- Get color at a point
local color = WindowGetPixel("mywin", 50, 50)
Note("Color: " .. string.format("0x%06X", color))

-- Check if pixel is white
if WindowGetPixel("mywin", x, y) == 0xFFFFFF then
    Note("Pixel is white")
end

```

## See Also

[[WindowSetPixel|Lua-API-0.3.0-WindowSetPixel]]

---

*Source: `world_miniwindows.cpp` line 926*