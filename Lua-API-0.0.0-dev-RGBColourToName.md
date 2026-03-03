# RGBColourToName

**Category:** [[Color Functions|Lua-API-0.0.0-dev-Colors]]

```lua
world.RGBColourToName(rgb)
```

Converts a BGR color value back to its color name. Only works for standard
X11/HTML colors; custom colors return an empty string.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `rgb` | number | BGR color value (0x00BBGGRR format) |

## Returns

**string**: Color name (e.g., "red", "blue"), or empty string if not a named color

## Example

```lua
local name = RGBColourToName(255)  -- Returns "red"
if name ~= "" then
    Note("Color name: " .. name)
else
    Note("Custom color")
end

```

## See Also

[[ColourNameToRGB|Lua-API-0.0.0-dev-ColourNameToRGB]]

---

*Source: `world_colors.cpp` line 244*