# WindowShow

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowShow(name, show)
```

Shows or hides a miniwindow. Hidden windows are not drawn but
retain their contents and hotspots.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `show` | boolean | true to show, false to hide |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Show the window
WindowShow("mywin", true)

-- Hide the window
WindowShow("mywin", false)

-- Toggle visibility
local visible = WindowInfo("mywin", 5)
WindowShow("mywin", not visible)

```

## See Also

[[WindowCreate|Lua-API-0.3.0-WindowCreate]], [[WindowDelete|Lua-API-0.3.0-WindowDelete]], [[WindowInfo|Lua-API-0.3.0-WindowInfo]]

---

*Source: `world_miniwindows.cpp` line 139*