# WindowScrollwheelHandler

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowScrollwheelHandler(name, hotspotId, scrollCallback)
```

Sets up mouse scroll wheel handling for a hotspot.
The hotspot must already exist (created with WindowAddHotspot).

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `hotspotId` | string | Hotspot ID to configure |
| `scrollCallback` | string | Function called on scroll wheel event |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist
  - eHotspotNotInstalled: Hotspot doesn't exist

## Example

```lua
-- Handle scroll events for zooming
WindowAddHotspot("mywin", "scroll_area", 0, 0, 0, 0, "", "", "", "", "", "", 0, 0)
WindowScrollwheelHandler("mywin", "scroll_area", "OnScroll")

function OnScroll(flags, hotspotId, delta)
    if delta > 0 then
        Note("Scroll up")
    else
        Note("Scroll down")
    end
end

```

## See Also

[[WindowAddHotspot|Lua-API-0.3.0-WindowAddHotspot]], [[WindowDragHandler|Lua-API-0.3.0-WindowDragHandler]]

---

*Source: `world_miniwindows.cpp` line 2721*