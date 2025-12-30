# WindowHotspotInfo

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowHotspotInfo(name, hotspotId, infoType)
```

Gets information about a miniwindow hotspot.

Info types:
1 = left coordinate
2 = top coordinate
3 = right coordinate
4 = bottom coordinate
5 = MouseOver callback name
6 = CancelMouseOver callback name
7 = MouseDown callback name
8 = CancelMouseDown callback name
9 = MouseUp callback name
10 = Tooltip text
11 = Cursor type
12 = Flags
13 = Drag move callback name
14 = Drag release callback name
15 = Drag flags

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `hotspotId` | string | Hotspot ID |
| `infoType` | number | Type of information (1-15) |

## Returns

**varies**: Requested information, or nil if hotspot doesn't exist

## Example

```lua
-- Get hotspot boundaries
local left = WindowHotspotInfo("mywin", "btn1", 1)
local top = WindowHotspotInfo("mywin", "btn1", 2)
local right = WindowHotspotInfo("mywin", "btn1", 3)
local bottom = WindowHotspotInfo("mywin", "btn1", 4)

```

## See Also

[[WindowAddHotspot|Lua-API-0.1.0-WindowAddHotspot]], [[WindowMoveHotspot|Lua-API-0.1.0-WindowMoveHotspot]], [[WindowHotspotList|Lua-API-0.1.0-WindowHotspotList]]

---

*Source: `world_miniwindows.cpp` line 2604*