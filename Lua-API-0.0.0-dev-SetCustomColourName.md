# SetCustomColourName

**Category:** [[Color Functions|Lua-API-0.0.0-dev-Colors]]

```lua
world.SetCustomColourName(whichColour, name)
```

Sets the display name for a custom color slot. This name appears in the
color configuration UI to help identify the purpose of each custom color.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `whichColour` | number | Custom color index 1-16 |
| `name` | string | Display name for the color (1-30 characters) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eBadParameter (30001): Index out of range or name too long

## Example

```lua
SetCustomColourName(1, "Combat Alert")
SetCustomColourName(2, "Channel Chat")

```

## See Also

[[GetCustomColourText|Lua-API-0.0.0-dev-GetCustomColourText]], [[SetCustomColourText|Lua-API-0.0.0-dev-SetCustomColourText]]

---

*Source: `world_colors.cpp` line 506*