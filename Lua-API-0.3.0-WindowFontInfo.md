# WindowFontInfo

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowFontInfo(name, fontId, infoType)
```

Returns information about a font in a miniwindow.

Info types:
1 = Font height in pixels
2 = Ascent (baseline to top)
3 = Descent (baseline to bottom)
4 = Internal leading
5 = External leading
6 = Average character width
7 = Maximum character width
8 = Weight (400=normal, 700=bold)
9 = Pitch and family
10 = Character set
11 = Italic flag (boolean)
12 = Underline flag (boolean)
13 = Strikeout flag (boolean)
14 = Font name (string)
15 = True if fixed-width font

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |
| `fontId` | string | Font identifier |
| `infoType` | number | Type of information (1-15) |

## Returns

**varies**: Requested information, or nil if font not found

## Example

```lua
-- Get font height for line spacing
local height = WindowFontInfo("mywin", "f", 1)
for i = 0, 5 do
    WindowText("mywin", "f", "Line " .. i, 10, i * height, 0, 0, 0xFFFFFF, false)
end

```

## See Also

[[WindowFont|Lua-API-0.3.0-WindowFont]], [[WindowText|Lua-API-0.3.0-WindowText]], [[WindowFontList|Lua-API-0.3.0-WindowFontList]]

---

*Source: `world_miniwindows.cpp` line 1243*