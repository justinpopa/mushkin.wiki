# WindowAddHotspot

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowAddHotspot(name, hotspotId, left, top, right, bottom, mouseOver, cancelMouseOver, mouseDown, cancelMouseDown, mouseUp, tooltipText, cursor, flags)
```

Creates an interactive hotspot (clickable area) in a miniwindow.
Hotspots respond to mouse events with Lua callback functions.

Cursor types:
0 = Arrow (default)
1 = Hand/pointer
6 = I-beam (text)
11 = Cross

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `hotspotId` | string | Unique identifier for this hotspot |
| `left` | number | Left coordinate (0 or negative = relative to right edge) |
| `top` | number | Top coordinate |
| `right` | number | Right coordinate (0 or negative = window edge) |
| `bottom` | number | Bottom coordinate (0 or negative = window edge) |
| `mouseOver` | string | Function called when mouse enters |
| `cancelMouseOver` | string | Function called when mouse leaves |
| `mouseDown` | string | Function called on mouse button press |
| `cancelMouseDown` | string | Function called if released outside |
| `mouseUp` | string | Function called on mouse button release inside |
| `tooltipText` | string | Tooltip to show on hover |
| `cursor` | number | Cursor type to display |
| `flags` | number | Hotspot behavior flags |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Create a clickable button
WindowAddHotspot("mywin", "btn1", 10, 10, 100, 40,
    "", "",           -- mouse over/cancel
    "", "",           -- mouse down/cancel
    "OnButtonClick",  -- mouse up
    "Click me!",      -- tooltip
    1, 0)             -- hand cursor, no flags

function OnButtonClick(flags, hotspotId)
    Note("Button clicked!")
end

```

## See Also

[[WindowDeleteHotspot|Lua-API-0.1.0-WindowDeleteHotspot]], [[WindowMoveHotspot|Lua-API-0.1.0-WindowMoveHotspot]], [[WindowHotspotInfo|Lua-API-0.1.0-WindowHotspotInfo]], [[WindowDragHandler|Lua-API-0.1.0-WindowDragHandler]]

---

*Source: `world_miniwindows.cpp` line 2047*