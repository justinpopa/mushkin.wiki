# AdjustColour

**Category:** [[Color Functions|Lua-API-0.0.0-dev-Colors]]

```lua
world.AdjustColour(colour, method)
```

Adjusts a color value using various transformation methods. Useful for
creating color variations (hover effects, disabled states, etc.).

Adjustment methods:
- 0: No change (returns input color)
- 1: Invert (flip all color channels)
- 2: Lighter (increase luminance by 2%)
- 3: Darker (decrease luminance by 2%)
- 4: Less saturation (decrease by 5%)
- 5: More saturation (increase by 5%)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `colour` | number | BGR color value (0x00BBGGRR format) |
| `method` | number | Adjustment method (0-5) |

## Returns

**number**: Adjusted BGR color value

## Example

```lua
local red = ColourNameToRGB("red")
local darkRed = AdjustColour(red, 3)  -- Darker
local invertedRed = AdjustColour(red, 1)  -- Inverted (cyan)

```

## See Also

[[ColourNameToRGB|Lua-API-0.0.0-dev-ColourNameToRGB]], [[PickColour|Lua-API-0.0.0-dev-PickColour]]

---

*Source: `world_colors.cpp` line 588*