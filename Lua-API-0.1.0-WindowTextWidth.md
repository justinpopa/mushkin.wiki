# WindowTextWidth

**Category:** [[MiniWindow Functions|Lua-API-0.1.0-MiniWindows]]

```lua
world.WindowTextWidth(name, fontId, text, unicode)
```

Measures the width of text without drawing it. Useful for layout
calculations, centering, and right-alignment.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `fontId` | string | Font identifier (from WindowFont) |
| `text` | string | Text to measure |
| `unicode` | boolean | true if text is Unicode encoded |

## Returns

**number**: Width in pixels, or 0 if window/font not found

## Example

```lua
-- Center text horizontally in a 200px window
WindowFont("mywin", "f", "Arial", 12, false, false, false, false)
local text = "Centered"
local width = WindowTextWidth("mywin", "f", text, false)
WindowText("mywin", "f", text, (200 - width) / 2, 10, 0, 0, 0xFFFFFF, false)

```

## See Also

[[WindowText|Lua-API-0.1.0-WindowText]], [[WindowFont|Lua-API-0.1.0-WindowFont]], [[WindowFontInfo|Lua-API-0.1.0-WindowFontInfo]]

---

*Source: `world_miniwindows.cpp` line 1200*