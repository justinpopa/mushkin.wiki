# WindowImageList

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowImageList(name)
```

Returns a table of all loaded image IDs in a miniwindow.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |

## Returns

**table**: Array of image ID strings (1-indexed), or empty table

## Example

```lua
-- List all images in the window
local images = WindowImageList("mywin")
for i, id in ipairs(images) do
    local w = WindowImageInfo("mywin", id, 1)
    local h = WindowImageInfo("mywin", id, 2)
    Note("Image: " .. id .. " (" .. w .. "x" .. h .. ")")
end

```

## See Also

[[WindowLoadImage|Lua-API-0.1.0-WindowLoadImage]], [[WindowImageInfo|Lua-API-0.1.0-WindowImageInfo]]

---

*Source: `world_miniwindows.cpp` line 1660*