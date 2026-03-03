# ColourNameToRGB

**Category:** [[Color Functions|Lua-API-0.0.0-dev-Colors]]

```lua
world.ColourNameToRGB(name)
```

Converts a color name to its BGR integer value. Supports X11/HTML color names
("red", "blue", "darkgreen") and hex strings ("#FF0000", "0xFF0000").

Returns BGR format (0x00BBGGRR) for MUSHclient compatibility.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Color name or hex string (case-insensitive) |

## Returns

**number**: BGR color value (0x00BBGGRR format)

## Example

```lua
local red = ColourNameToRGB("red")
local blue = ColourNameToRGB("#0000FF")
ColourNote(red, 0, "Red text!")

```

## See Also

[[RGBColourToName|Lua-API-0.0.0-dev-RGBColourToName]], [[AdjustColour|Lua-API-0.0.0-dev-AdjustColour]]

---

*Source: `world_colors.cpp` line 219*