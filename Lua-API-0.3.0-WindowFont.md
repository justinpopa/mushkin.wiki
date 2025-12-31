# WindowFont

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowFont(name, fontId, fontName, size, bold, italic, underline, strikeout)
```

Creates or updates a named font for use with WindowText.
Fonts are stored per-miniwindow and referenced by fontId.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `fontId` | string | Unique font identifier for this window |
| `fontName` | string | System font name (e.g., "Arial", "Courier New") |
| `size` | number | Font size in points |
| `bold` | boolean | true for bold weight |
| `italic` | boolean | true for italic style |
| `underline` | boolean | true for underlined text |
| `strikeout` | boolean | true for strikethrough text |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchWindow: Window doesn't exist

## Example

```lua
-- Create a 12pt bold Arial font
WindowFont("mywin", "title", "Arial", 12, true, false, false, false)

-- Create a monospace font for code
WindowFont("mywin", "code", "Courier New", 10, false, false, false, false)

-- Use the font to draw text
WindowText("mywin", "title", "Hello World", 10, 10, 0, 0, 0xFFFFFF, false)

```

## See Also

[[WindowText|Lua-API-0.3.0-WindowText]], [[WindowTextWidth|Lua-API-0.3.0-WindowTextWidth]], [[WindowFontInfo|Lua-API-0.3.0-WindowFontInfo]], [[WindowFontList|Lua-API-0.3.0-WindowFontList]]

---

*Source: `world_miniwindows.cpp` line 1084*