# WindowLoadImage

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowLoadImage(name, imageId, filename)
```

Loads an image file into a miniwindow for later drawing.
Supports PNG, BMP, JPG, GIF, and other common formats.
Pass an empty filename to remove a previously loaded image.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `imageId` | string | Unique ID to reference this image |
| `filename` | string | Path to image file, or "" to remove |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist
  - eFileNotFound (30051): Image file not found or unreadable

## Example

```lua
-- Load an image
WindowLoadImage("mywin", "logo", "C:/Images/logo.png")
WindowDrawImage("mywin", "logo", 10, 10, 0, 0, 1)

-- Remove the image to free memory
WindowLoadImage("mywin", "logo", "")

```

## See Also

[[WindowDrawImage|Lua-API-0.1.0-WindowDrawImage]], [[WindowImageInfo|Lua-API-0.1.0-WindowImageInfo]], [[WindowImageList|Lua-API-0.1.0-WindowImageList]], [[WindowLoadImageMemory|Lua-API-0.1.0-WindowLoadImageMemory]]

---

*Source: `world_miniwindows.cpp` line 1370*