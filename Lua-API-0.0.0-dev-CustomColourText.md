# CustomColourText

**Category:** [[Color Functions|Lua-API-0.0.0-dev-Colors]]

```lua
world.CustomColourText(whichColour [, newValue])
```

Compatibility alias for the MUSHclient COM property CustomColourText.
With one argument acts as a getter; with two acts as a setter.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `whichColour` | number | Custom color index 1-16 |
| `newValue` | number, optional | BGR color value to set |

## Returns

**number|nothing**: Current BGR value when getting; nothing when setting

## See Also

[[GetCustomColourText|Lua-API-0.0.0-dev-GetCustomColourText]], [[SetCustomColourText|Lua-API-0.0.0-dev-SetCustomColourText]]

---

*Source: `world_colors.cpp` line 735*