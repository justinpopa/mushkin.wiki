# WindowDrawImage

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowDrawImage(name, imageId, left, top, right, bottom, mode, srcLeft, srcTop, srcRight, srcBottom)
```

Draws a loaded image to the miniwindow with optional scaling and
sprite sheet support. Source coordinates allow drawing a portion.

Draw modes:
1 = Copy (opaque)
2 = Transparent copy (top-left pixel color is transparent)
3 = Stretch to fit destination rectangle

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `imageId` | string | Image identifier (from WindowLoadImage) |
| `left` | number | Destination left |
| `top` | number | Destination top |
| `right` | number | Destination right (0 = use image width) |
| `bottom` | number | Destination bottom (0 = use image height) |
| `mode` | number | Draw mode (1-3) |
| `srcLeft` | number | Source left (default 0) |
| `srcTop` | number | Source top (default 0) |
| `srcRight` | number | Source right (default 0 = full width) |
| `srcBottom` | number | Source bottom (default 0 = full height) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist
  - eImageNotInstalled: Image not found

## Example

```lua
-- Draw image at position
WindowLoadImage("mywin", "bg", "background.png")
WindowDrawImage("mywin", "bg", 0, 0, 0, 0, 1)

-- Draw a sprite from a sheet (extract 32x32 tile at row 2, col 3)
WindowDrawImage("mywin", "sheet", 10, 10, 42, 42, 1, 64, 32, 96, 64)

```

## See Also

[[WindowLoadImage|Lua-API-0.1.0-WindowLoadImage]], [[WindowBlendImage|Lua-API-0.1.0-WindowBlendImage]], [[WindowDrawImageAlpha|Lua-API-0.1.0-WindowDrawImageAlpha]]

---

*Source: `world_miniwindows.cpp` line 1438*