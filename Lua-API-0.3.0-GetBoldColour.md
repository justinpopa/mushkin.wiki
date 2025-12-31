# GetBoldColour

**Category:** [[Color Functions|Lua-API-0.3.0-Colors]]

```lua
world.GetBoldColour(whichColour)
```

Gets the bold (high-intensity) ANSI color value from the world's color palette.
These are the bright versions of the 8 ANSI colors, used when bold/bright
attribute is active.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `whichColour` | number | Color index 1-8 (1=bright black, 2=bright red, etc.) |

## Returns

**number**: BGR color value, or 0 if index out of range

## Example

```lua
local brightRed = GetBoldColour(2)  -- Get bold/bright red

```

## See Also

[[GetNormalColour|Lua-API-0.3.0-GetNormalColour]], [[SetBoldColour|Lua-API-0.3.0-SetBoldColour]]

---

*Source: `world_colors.cpp` line 305*