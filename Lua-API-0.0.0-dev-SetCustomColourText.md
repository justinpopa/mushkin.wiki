# SetCustomColourText

**Category:** [[Color Functions|Lua-API-0.0.0-dev-Colors]]

```lua
world.SetCustomColourText(whichColour, rgb)
```

Sets the foreground (text) color for a custom color slot. Custom colors
are used for Note() output and trigger highlighting.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `whichColour` | number | Custom color index 1-16 |
| `rgb` | number | BGR color value (0x00BBGGRR format) |

## Example

```lua
-- Set custom color 1 to gold text
SetCustomColourText(1, ColourNameToRGB("gold"))

```

## See Also

[[GetCustomColourText|Lua-API-0.0.0-dev-GetCustomColourText]], [[SetCustomColourBackground|Lua-API-0.0.0-dev-SetCustomColourBackground]]

---

*Source: `world_colors.cpp` line 389*