# WindowLoadImageMemory

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowLoadImageMemory(name, imageId, data, alpha)
```

Loads an image from a string containing raw image data.
Supports PNG, BMP, JPG, GIF and other common formats.
Useful for loading embedded images or images from network.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `imageId` | string | Image identifier |
| `data` | string | Binary string containing image data |
| `alpha` | boolean | true to preserve alpha channel (optional) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Load image from base64-encoded data
local imgData = base64.decode(encodedPng)
WindowLoadImageMemory("mywin", "icon", imgData, true)

-- Load image from HTTP response
-- (assumes you have image data in a string)
WindowLoadImageMemory("mywin", "avatar", httpResponseBody, true)

```

## See Also

[[WindowLoadImage|Lua-API-0.3.0-WindowLoadImage]], [[WindowDrawImage|Lua-API-0.3.0-WindowDrawImage]]

---

*Source: `world_miniwindows.cpp` line 2993*