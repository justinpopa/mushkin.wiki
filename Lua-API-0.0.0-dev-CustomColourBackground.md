# CustomColourBackground

**Category:** [[Color Functions|Lua-API-0.0.0-dev-Colors]]

```lua
world.CustomColourBackground(whichColour [, newValue])
```

Compatibility alias for the MUSHclient COM property CustomColourBackground.
With one argument acts as a getter; with two acts as a setter.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `whichColour` | number | Custom color index 1-16 |
| `newValue` | number, optional | BGR color value to set |

## Returns

**number|nothing**: Current BGR value when getting; nothing when setting

## See Also

[[GetCustomColourBackground|Lua-API-0.0.0-dev-GetCustomColourBackground]], [[SetCustomColourBackground|Lua-API-0.0.0-dev-SetCustomColourBackground]]

---

*Source: `world_colors.cpp` line 755*