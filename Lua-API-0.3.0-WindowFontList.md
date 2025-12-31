# WindowFontList

**Category:** [[MiniWindow Functions|Lua-API-0.3.0-MiniWindows]]

```lua
world.WindowFontList(name)
```

Returns a table of all font IDs defined in a miniwindow.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Miniwindow name |

## Returns

**table**: Array of font ID strings (1-indexed)

## Example

```lua
-- List all fonts in the window
local fonts = WindowFontList("mywin")
for i, fontId in ipairs(fonts) do
    local height = WindowFontInfo("mywin", fontId, 1)
    Note("Font: " .. fontId .. " height: " .. height)
end

```

## See Also

[[WindowFont|Lua-API-0.3.0-WindowFont]], [[WindowFontInfo|Lua-API-0.3.0-WindowFontInfo]]

---

*Source: `world_miniwindows.cpp` line 1324*