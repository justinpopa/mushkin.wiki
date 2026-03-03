# PickColour

**Category:** [[Color Functions|Lua-API-0.0.0-dev-Colors]]

```lua
world.PickColour(suggested)
```

Opens a system color picker dialog for the user to select a color. This is
useful for letting users customize plugin colors interactively.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `suggested` | number | Initial color to display (BGR format), or -1 for default white |

## Returns

**number**: Selected BGR color value, or -1 if the user cancelled

## Example

```lua
local currentColor = GetCustomColourText(1)
local newColor = PickColour(currentColor)
if newColor ~= -1 then
    SetCustomColourText(1, newColor)
    Note("Color updated!")
end

```

## See Also

[[ColourNameToRGB|Lua-API-0.0.0-dev-ColourNameToRGB]], [[AdjustColour|Lua-API-0.0.0-dev-AdjustColour]]

---

*Source: `world_colors.cpp` line 538*