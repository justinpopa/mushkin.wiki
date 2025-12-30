# WindowResize

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowResize(name, width, height, backgroundColor)
```

Resizes a miniwindow and recreates its drawing surface.
Existing content is preserved where possible; new areas are
filled with the background color.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `width` | number | New width in pixels |
| `height` | number | New height in pixels |
| `backgroundColor` | number | Background color (BGR format) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Resize window to 300x200 with black background
WindowResize("mywin", 300, 200, 0x000000)

-- Double the window size
local w = WindowInfo("mywin", 3)
local h = WindowInfo("mywin", 4)
WindowResize("mywin", w * 2, h * 2, 0x000000)

```

## See Also

[[WindowCreate|Lua-API-0.1.0-WindowCreate]], [[WindowInfo|Lua-API-0.1.0-WindowInfo]]

---

*Source: `world_miniwindows.cpp` line 515*