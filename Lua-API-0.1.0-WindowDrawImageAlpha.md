# WindowDrawImageAlpha

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowDrawImageAlpha(name, imageId, left, top, right, bottom, opacity, srcLeft, srcTop)
```

Draws a 32-bit image using its embedded alpha channel for transparency.
An additional opacity multiplier can be applied.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `imageId` | string | Image identifier (must have alpha channel) |
| `left` | number | Destination left coordinate |
| `top` | number | Destination top coordinate |
| `right` | number | Destination right (0 = window width) |
| `bottom` | number | Destination bottom (0 = window height) |
| `opacity` | number | Additional opacity (0.0 = transparent, 1.0 = use image alpha) |
| `srcLeft` | number | Source left coordinate |
| `srcTop` | number | Source top coordinate |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Draw PNG with transparency
WindowLoadImage("mywin", "icon", "icon.png")
WindowDrawImageAlpha("mywin", "icon", 10, 10, 0, 0, 1.0, 0, 0)

-- Draw at 50% opacity
WindowDrawImageAlpha("mywin", "icon", 10, 10, 0, 0, 0.5, 0, 0)

```

## See Also

[[WindowGetImageAlpha|Lua-API-0.1.0-WindowGetImageAlpha]], [[WindowMergeImageAlpha|Lua-API-0.1.0-WindowMergeImageAlpha]], [[WindowBlendImage|Lua-API-0.1.0-WindowBlendImage]]

---

*Source: `world_miniwindows.cpp` line 1796*