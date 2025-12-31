# WindowDragHandler

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowDragHandler(name, hotspotId, moveCallback, releaseCallback, flags)
```

Sets up drag-and-drop handling for a miniwindow hotspot.
The hotspot must already exist (created with WindowAddHotspot).

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `hotspotId` | string | Hotspot ID to configure |
| `moveCallback` | string | Function called during drag (on mouse move) |
| `releaseCallback` | string | Function called when drag ends |
| `flags` | number | Drag-and-drop flags |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist
  - eHotspotNotInstalled: Hotspot doesn't exist

## Example

```lua
-- Make a window draggable
WindowAddHotspot("mywin", "drag", 0, 0, 0, 0, "", "", "", "", "", "", 0, 0)
WindowDragHandler("mywin", "drag", "OnDrag", "OnDragEnd", 0)

function OnDrag(flags, hotspotId, x, y)
    local newX = WindowInfo("mywin", 10) + x
    local newY = WindowInfo("mywin", 11) + y
    WindowPosition("mywin", newX, newY, 0, 2)
end

```

## See Also

[[WindowAddHotspot|Lua-API-0.3.0-WindowAddHotspot]], [[WindowMoveHotspot|Lua-API-0.3.0-WindowMoveHotspot]], [[WindowScrollwheelHandler|Lua-API-0.3.0-WindowScrollwheelHandler]]

---

*Source: `world_miniwindows.cpp` line 2280*