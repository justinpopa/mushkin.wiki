# BoldColour

**Category:** [[Color Functions|Lua-API-0.0.0-dev-Colors]]

```lua
world.BoldColour(whichColour [, newValue])
```

Compatibility alias for the MUSHclient COM property BoldColour.
With one argument acts as a getter; with two acts as a setter.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `whichColour` | number | Color index 1-8 |
| `newValue` | number, optional | BGR color value to set |

## Returns

**number|nothing**: Current BGR value when getting; nothing when setting

## See Also

[[GetBoldColour|Lua-API-0.0.0-dev-GetBoldColour]], [[SetBoldColour|Lua-API-0.0.0-dev-SetBoldColour]]

---

*Source: `world_colors.cpp` line 715*