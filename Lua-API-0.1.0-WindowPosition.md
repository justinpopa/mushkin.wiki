# WindowPosition

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowPosition(name, left, top, position, flags)
```

Changes the position of an existing miniwindow without recreating it.
Use this for animations or dynamic positioning.

Position modes:
- 0: Custom position    5: Center left
- 1: Top left           6: Center
- 2: Top center         7: Center right
- 3: Top right          8: Bottom center
- 4: Bottom left        9: Bottom right

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `left` | number | Left position (used with absolute flag) |
| `top` | number | Top position (used with absolute flag) |
| `position` | number | Position mode (0-9) |
| `flags` | number | Positioning flags (0x02 = absolute position) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Move to absolute position
WindowPosition("mywin", 100, 50, 0, 2)

-- Snap to bottom-right corner
WindowPosition("mywin", 0, 0, 9, 0)

```

## See Also

[[WindowCreate|Lua-API-0.1.0-WindowCreate]], [[WindowInfo|Lua-API-0.1.0-WindowInfo]], [[WindowSetZOrder|Lua-API-0.1.0-WindowSetZOrder]]

---

*Source: `world_miniwindows.cpp` line 190*