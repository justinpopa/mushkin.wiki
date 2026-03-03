# NormalColour

**Category:** [[Color Functions|Lua-API-0.0.0-dev-Colors]]

```lua
world.NormalColour(whichColour [, newValue])
```

Compatibility alias for the MUSHclient COM property NormalColour.
With one argument acts as a getter (returns the current color value).
With two arguments acts as a setter (sets the color and returns nothing).

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `whichColour` | number | Color index 1-8 |
| `newValue` | number, optional | BGR color value to set |

## Returns

**number|nothing**: Current BGR value when getting; nothing when setting

## See Also

[[GetNormalColour|Lua-API-0.0.0-dev-GetNormalColour]], [[SetNormalColour|Lua-API-0.0.0-dev-SetNormalColour]]

---

*Source: `world_colors.cpp` line 694*