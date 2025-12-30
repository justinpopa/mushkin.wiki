# WindowSetPixel

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowSetPixel(name, x, y, color)
```

Sets the color of a single pixel.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `x` | number | X coordinate |
| `y` | number | Y coordinate |
| `color` | number | Pixel color (BGR format) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Draw a red pixel at (50, 50)
WindowSetPixel("mywin", 50, 50, 0x0000FF)

-- Draw a pattern of pixels
for i = 0, 99 do
    WindowSetPixel("mywin", i, i, 0xFFFFFF)
end

```

## See Also

[[WindowGetPixel|Lua-API-0.1.0-WindowGetPixel]], [[WindowLine|Lua-API-0.1.0-WindowLine]]

---

*Source: `world_miniwindows.cpp` line 881*