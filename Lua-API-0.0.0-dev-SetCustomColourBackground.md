# SetCustomColourBackground

**Category:** [[Color Functions|Lua-API-0.0.0-dev-Colors]]

```lua
world.SetCustomColourBackground(whichColour, rgb)
```

Sets the background color for a custom color slot. Custom colors are used
for Note() output and trigger highlighting.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `whichColour` | number | Custom color index 1-16 |
| `rgb` | number | BGR color value (0x00BBGGRR format) |

## Example

```lua
-- Set custom color 1 background to dark blue
SetCustomColourBackground(1, ColourNameToRGB("navy"))

```

## See Also

[[GetCustomColourBackground|Lua-API-0.0.0-dev-GetCustomColourBackground]], [[SetCustomColourText|Lua-API-0.0.0-dev-SetCustomColourText]]

---

*Source: `world_colors.cpp` line 419*