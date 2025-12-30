# WindowText

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowText(name, fontId, text, left, top, right, bottom, color, unicode)
```

Draws text using a previously created font. Returns the text width
to allow for measuring and positioning.

If right and bottom are 0, text is drawn at the specified position
without clipping. Otherwise, text is clipped to the rectangle.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `fontId` | string | Font identifier (from WindowFont) |
| `text` | string | Text to draw |
| `left` | number | Left position |
| `top` | number | Top position |
| `right` | number | Right clip boundary (0 = no clipping) |
| `bottom` | number | Bottom clip boundary (0 = no clipping) |
| `color` | number | Text color (BGR format) |
| `unicode` | boolean | true if text is Unicode encoded |

## Returns

**number**: Width of the drawn text in pixels

## Example

```lua
-- Simple text drawing
WindowFont("mywin", "f", "Arial", 12, false, false, false, false)
local width = WindowText("mywin", "f", "Hello!", 10, 10, 0, 0, 0xFFFFFF, false)
Note("Text width: " .. width)

-- Right-aligned text
local text = "Score: 100"
local tw = WindowTextWidth("mywin", "f", text, false)
WindowText("mywin", "f", text, 190 - tw, 10, 0, 0, 0xFFFFFF, false)

```

## See Also

[[WindowFont|Lua-API-0.1.0-WindowFont]], [[WindowTextWidth|Lua-API-0.1.0-WindowTextWidth]], [[WindowFontInfo|Lua-API-0.1.0-WindowFontInfo]]

---

*Source: `world_miniwindows.cpp` line 1140*