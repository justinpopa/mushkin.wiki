# WindowBlendImage

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowBlendImage(name, imageId, left, top, right, bottom, mode, opacity, srcLeft, srcTop, srcRight, srcBottom)
```

Draws an image with opacity and blend modes for visual effects.

Blend modes:
1 = Normal (alpha blend)
2 = Multiply (darkens)
3 = Screen (lightens)
4 = Overlay (contrast)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `imageId` | string | Image identifier |
| `left` | number | Destination left |
| `top` | number | Destination top |
| `right` | number | Destination right (0 = window width) |
| `bottom` | number | Destination bottom (0 = window height) |
| `mode` | number | Blend mode (1-4) |
| `opacity` | number | Opacity from 0.0 (transparent) to 1.0 (opaque) |
| `srcLeft` | number | Source left (default 0) |
| `srcTop` | number | Source top (default 0) |
| `srcRight` | number | Source right (default 0) |
| `srcBottom` | number | Source bottom (default 0) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Draw semi-transparent image
WindowBlendImage("mywin", "overlay", 0, 0, 0, 0, 1, 0.5, 0, 0, 0, 0)

-- Apply darkening effect with multiply blend
WindowBlendImage("mywin", "shadow", 0, 0, 0, 0, 2, 0.7, 0, 0, 0, 0)

```

## See Also

[[WindowDrawImage|Lua-API-0.3.0-WindowDrawImage]], [[WindowDrawImageAlpha|Lua-API-0.3.0-WindowDrawImageAlpha]], [[WindowMergeImageAlpha|Lua-API-0.3.0-WindowMergeImageAlpha]]

---

*Source: `world_miniwindows.cpp` line 1505*