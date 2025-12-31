# GetCustomColourBackground

**Category:** [[Color Functions|Lua-API-0.3.0-Colors]]

```lua
world.GetCustomColourBackground(whichColour)
```

Gets the background color for a custom color slot.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `whichColour` | number | Custom color index 1-16 |

## Returns

**number**: BGR color value, or 0 if index out of range

## Example

```lua
local backColor = GetCustomColourBackground(1)

```

## See Also

[[SetCustomColourBackground|Lua-API-0.3.0-SetCustomColourBackground]], [[GetCustomColourText|Lua-API-0.3.0-GetCustomColourText]]

---

*Source: `world_colors.cpp` line 482*