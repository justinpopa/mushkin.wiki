# GetCustomColourText

**Category:** [[Color Functions|Lua-API-0.0.0-dev-Colors]]

```lua
world.GetCustomColourText(whichColour)
```

Gets the foreground (text) color for a custom color slot.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `whichColour` | number | Custom color index 1-16 |

## Returns

**number**: BGR color value, or 0 if index out of range

## Example

```lua
local textColor = GetCustomColourText(1)
Note("Custom 1 text color: " .. textColor)

```

## See Also

[[SetCustomColourText|Lua-API-0.0.0-dev-SetCustomColourText]], [[GetCustomColourBackground|Lua-API-0.0.0-dev-GetCustomColourBackground]]

---

*Source: `world_colors.cpp` line 449*