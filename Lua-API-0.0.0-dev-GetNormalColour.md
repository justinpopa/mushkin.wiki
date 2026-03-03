# GetNormalColour

**Category:** [[Color Functions|Lua-API-0.0.0-dev-Colors]]

```lua
world.GetNormalColour(whichColour)
```

Gets the normal (non-bold) ANSI color value from the world's color palette.
These are the base 8 ANSI colors (black, red, green, yellow, blue, magenta,
cyan, white).

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `whichColour` | number | Color index 1-8 (1=black, 2=red, 3=green, etc.) |

## Returns

**number**: BGR color value, or 0 if index out of range

## Example

```lua
local red = GetNormalColour(2)  -- Get normal red
Note("Normal red is: " .. red)

```

## See Also

[[GetBoldColour|Lua-API-0.0.0-dev-GetBoldColour]], [[SetNormalColour|Lua-API-0.0.0-dev-SetNormalColour]]

---

*Source: `world_colors.cpp` line 270*