# WindowHotspotTooltip

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowHotspotTooltip(name, hotspotId, tooltipText)
```

Sets or updates the tooltip text for a hotspot.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `hotspotId` | string | Hotspot ID |
| `tooltipText` | string | New tooltip text |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist
  - eHotspotNotInstalled: Hotspot doesn't exist

## Example

```lua
-- Update tooltip dynamically
WindowHotspotTooltip("mywin", "hp_bar", "HP: 50/100")

```

## See Also

[[WindowAddHotspot|Lua-API-0.1.0-WindowAddHotspot]], [[WindowHotspotInfo|Lua-API-0.1.0-WindowHotspotInfo]]

---

*Source: `world_miniwindows.cpp` line 2235*