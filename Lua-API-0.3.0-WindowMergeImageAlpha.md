# WindowMergeImageAlpha

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowMergeImageAlpha(name, imageId, maskId, left, top, right, bottom, mode, opacity, srcLeft, srcTop, srcRight, srcBottom)
```

Draws an image using a separate grayscale image as an alpha mask.
White areas in the mask are opaque, black areas are transparent.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `imageId` | string | Main image identifier |
| `maskId` | string | Mask image identifier (grayscale) |
| `left` | number | Destination left coordinate |
| `top` | number | Destination top coordinate |
| `right` | number | Destination right (0 = window width) |
| `bottom` | number | Destination bottom (0 = window height) |
| `mode` | number | Blend mode (0 = normal, 1 = color key) |
| `opacity` | number | Additional opacity (0.0-1.0) |
| `srcLeft` | number | Source left coordinate |
| `srcTop` | number | Source top coordinate |
| `srcRight` | number | Source right coordinate |
| `srcBottom` | number | Source bottom coordinate |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Apply a mask to an image
WindowLoadImage("mywin", "photo", "photo.jpg")
WindowLoadImage("mywin", "mask", "mask.png")
WindowMergeImageAlpha("mywin", "photo", "mask", 0, 0, 0, 0, 0, 1.0, 0, 0, 0, 0)

```

## See Also

[[WindowDrawImageAlpha|Lua-API-0.3.0-WindowDrawImageAlpha]], [[WindowGetImageAlpha|Lua-API-0.3.0-WindowGetImageAlpha]]

---

*Source: `world_miniwindows.cpp` line 1852*