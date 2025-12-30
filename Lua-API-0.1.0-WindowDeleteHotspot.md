# WindowDeleteHotspot

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowDeleteHotspot(name, hotspotId)
```

Deletes a specific hotspot from a miniwindow.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `hotspotId` | string | Hotspot ID to delete |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist
  - eHotspotNotInstalled: Hotspot doesn't exist

## Example

```lua
-- Remove a button
WindowDeleteHotspot("mywin", "btn1")

```

## See Also

[[WindowAddHotspot|Lua-API-0.1.0-WindowAddHotspot]], [[WindowDeleteAllHotspots|Lua-API-0.1.0-WindowDeleteAllHotspots]], [[WindowHotspotList|Lua-API-0.1.0-WindowHotspotList]]

---

*Source: `world_miniwindows.cpp` line 2158*