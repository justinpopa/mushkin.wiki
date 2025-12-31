# WindowImageInfo

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowImageInfo(name, imageId, infoType)
```

Returns information about a loaded image.

Info types:
1 = Image width in pixels
2 = Image height in pixels

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `imageId` | string | Image identifier |
| `infoType` | number | Type of information (1 or 2) |

## Returns

**number**: Requested info, or nil if image/window not found

## Example

```lua
-- Get image dimensions
local width = WindowImageInfo("mywin", "logo", 1)
local height = WindowImageInfo("mywin", "logo", 2)
Note("Image size: " .. width .. "x" .. height)

```

## See Also

[[WindowLoadImage|Lua-API-0.3.0-WindowLoadImage]], [[WindowImageList|Lua-API-0.3.0-WindowImageList]]

---

*Source: `world_miniwindows.cpp` line 1613*