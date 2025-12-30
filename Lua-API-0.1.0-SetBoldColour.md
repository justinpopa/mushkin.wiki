# SetBoldColour

**Category:** [[Color Functions|Lua-API-0.1.0-Colors]]

```lua
world.SetBoldColour(whichColour, rgb)
```

Sets a bold (high-intensity) ANSI color in the world's color palette.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `whichColour` | number | Color index 1-8 (1=bright black, 2=bright red, etc.) |
| `rgb` | number | BGR color value (0x00BBGGRR format) |

## Example

```lua
-- Make bold red even brighter
SetBoldColour(2, 0x0000FF)  -- Pure red

```

## See Also

[[GetBoldColour|Lua-API-0.1.0-GetBoldColour]], [[SetNormalColour|Lua-API-0.1.0-SetNormalColour]]

---

*Source: `world_colors.cpp` line 367*