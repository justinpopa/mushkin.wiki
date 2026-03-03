# SetNormalColour

**Category:** [[Color Functions|Lua-API-0.0.0-dev-Colors]]

```lua
world.SetNormalColour(whichColour, rgb)
```

Sets a normal (non-bold) ANSI color in the world's color palette.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `whichColour` | number | Color index 1-8 (1=black, 2=red, etc.) |
| `rgb` | number | BGR color value (0x00BBGGRR format) |

## Example

```lua
-- Make normal red darker
SetNormalColour(2, ColourNameToRGB("darkred"))

```

## See Also

[[GetNormalColour|Lua-API-0.0.0-dev-GetNormalColour]], [[SetBoldColour|Lua-API-0.0.0-dev-SetBoldColour]]

---

*Source: `world_colors.cpp` line 331*