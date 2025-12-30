# WindowDeleteAllHotspots

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowDeleteAllHotspots(name)
```

Deletes all hotspots from a miniwindow.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Clear all hotspots before rebuilding UI
WindowDeleteAllHotspots("mywin")

```

## See Also

[[WindowAddHotspot|Lua-API-0.1.0-WindowAddHotspot]], [[WindowDeleteHotspot|Lua-API-0.1.0-WindowDeleteHotspot]], [[WindowHotspotList|Lua-API-0.1.0-WindowHotspotList]]

---

*Source: `world_miniwindows.cpp` line 2201*