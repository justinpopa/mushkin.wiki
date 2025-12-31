# WindowGetImageAlpha

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowGetImageAlpha(name, imageId, left, top, right, bottom, srcLeft, srcTop)
```

Extracts the alpha channel from a 32-bit image and draws it
as a grayscale image (white = opaque, black = transparent).

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `imageId` | string | Image identifier (must have alpha channel) |
| `left` | number | Destination left coordinate |
| `top` | number | Destination top coordinate |
| `right` | number | Destination right (0 = window width) |
| `bottom` | number | Destination bottom (0 = window height) |
| `srcLeft` | number | Source left coordinate |
| `srcTop` | number | Source top coordinate |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Visualize the alpha channel of an image
WindowGetImageAlpha("mywin", "sprite", 0, 0, 0, 0, 0, 0)

```

## See Also

[[WindowDrawImageAlpha|Lua-API-0.3.0-WindowDrawImageAlpha]], [[WindowMergeImageAlpha|Lua-API-0.3.0-WindowMergeImageAlpha]]

---

*Source: `world_miniwindows.cpp` line 1746*