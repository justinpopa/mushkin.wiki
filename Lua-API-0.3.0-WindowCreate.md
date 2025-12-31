# WindowCreate

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowCreate(name, left, top, width, height, position, flags, bgColor)
```

Creates a new miniwindow or updates an existing one. Miniwindows are
overlay graphics that can display custom content, images, and hotspots.

Position modes:
- 0: Custom position (left/top ignored unless absolute flag set)
- 1: Top left       5: Center left
- 2: Top center     6: Center
- 3: Top right      7: Center right
- 4: Bottom left    8: Bottom center
- 9: Bottom right

Flag values (combine with bitwise OR):
- 0x00: Use position mode
- 0x02: Absolute position (use left/top directly)
- 0x04: Transparent background
- 0x08: Draw underneath text

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Unique window identifier |
| `left` | number | Left position or X offset |
| `top` | number | Top position or Y offset |
| `width` | number | Window width in pixels (0 for font setup) |
| `height` | number | Window height in pixels (0 for font setup) |
| `position` | number | Position mode (0-9) |
| `flags` | number | Positioning and drawing flags |
| `bgColor` | number | Background color in BGR format (0x00BBGGRR) |

## Returns

**number**: Error code:
  - eOK (0): Success

## Example

```lua
-- Create a 200x100 window at top-left with blue background
WindowCreate("mywin", 0, 0, 200, 100, 1, 0, 0xFF0000)

-- Create at absolute position (10, 20) with red background
WindowCreate("stats", 10, 20, 150, 80, 0, 2, 0x0000FF)

```

## See Also

[[WindowShow|Lua-API-0.3.0-WindowShow]], [[WindowDelete|Lua-API-0.3.0-WindowDelete]], [[WindowResize|Lua-API-0.3.0-WindowResize]], [[WindowPosition|Lua-API-0.3.0-WindowPosition]]

---

*Source: `world_miniwindows.cpp` line 38*