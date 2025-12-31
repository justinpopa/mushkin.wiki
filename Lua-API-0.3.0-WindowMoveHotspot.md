# WindowMoveHotspot

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowMoveHotspot(name, hotspotId, left, top, right, bottom)
```

Moves or resizes an existing hotspot to a new location.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `hotspotId` | string | Hotspot ID to move |
| `left` | number | New left coordinate (0 or negative = relative to edge) |
| `top` | number | New top coordinate |
| `right` | number | New right coordinate (0 or negative = window edge) |
| `bottom` | number | New bottom coordinate (0 or negative = window edge) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist
  - eHotspotNotInstalled: Hotspot doesn't exist

## Example

```lua
-- Move button to new position
WindowMoveHotspot("mywin", "btn1", 50, 50, 150, 80)

-- Resize to cover entire window
WindowMoveHotspot("mywin", "fullscreen", 0, 0, 0, 0)

```

## See Also

[[WindowAddHotspot|Lua-API-0.3.0-WindowAddHotspot]], [[WindowHotspotInfo|Lua-API-0.3.0-WindowHotspotInfo]], [[WindowDragHandler|Lua-API-0.3.0-WindowDragHandler]]

---

*Source: `world_miniwindows.cpp` line 2538*