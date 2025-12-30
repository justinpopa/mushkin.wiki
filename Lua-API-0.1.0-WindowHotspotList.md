# WindowHotspotList

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowHotspotList(name)
```

Returns a table of all hotspot IDs in a miniwindow.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |

## Returns

**table**: Array of hotspot ID strings (1-indexed), or nil if window not found

## Example

```lua
-- List all hotspots in a window
local hotspots = WindowHotspotList("mywin")
if hotspots then
    for i, id in ipairs(hotspots) do
        Note("Hotspot: " .. id)
    end
end

```

## See Also

[[WindowAddHotspot|Lua-API-0.1.0-WindowAddHotspot]], [[WindowDeleteHotspot|Lua-API-0.1.0-WindowDeleteHotspot]], [[WindowHotspotInfo|Lua-API-0.1.0-WindowHotspotInfo]]

---

*Source: `world_miniwindows.cpp` line 2815*