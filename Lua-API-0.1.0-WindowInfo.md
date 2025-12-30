# WindowInfo

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowInfo(name, infoType)
```

Returns various information about a miniwindow.

Info types:
1 = left position (from WindowCreate)
2 = top position (from WindowCreate)
3 = width in pixels
4 = height in pixels
5 = show flag (true if visible)
6 = hidden flag (true if hidden)
7 = layout/position mode
8 = flags value
9 = background color (BGR)
10 = rect left (actual position after layout)
11 = rect top
12 = rect right
13 = rect bottom
14 = last mouse X (miniwindow-relative)
15 = last mouse Y (miniwindow-relative)
16 = last mouse update count
17 = client mouse X (output-window-relative)
18 = client mouse Y (output-window-relative)
19 = mouse-over hotspot ID (string)
20 = mouse-down hotspot ID (string)
22 = z-order value

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `infoType` | number | Type of information to retrieve (1-22) |

## Returns

**varies**: Requested information, or nil if window doesn't exist

## Example

```lua
-- Get window dimensions
local width = WindowInfo("mywin", 3)
local height = WindowInfo("mywin", 4)
Note("Window size: " .. width .. "x" .. height)

-- Check if window is visible
if WindowInfo("mywin", 5) then
    Note("Window is visible")
end

-- Get mouse position in window
local mx = WindowInfo("mywin", 14)
local my = WindowInfo("mywin", 15)

```

## See Also

[[WindowCreate|Lua-API-0.1.0-WindowCreate]], [[WindowShow|Lua-API-0.1.0-WindowShow]], [[WindowPosition|Lua-API-0.1.0-WindowPosition]]

---

*Source: `world_miniwindows.cpp` line 349*