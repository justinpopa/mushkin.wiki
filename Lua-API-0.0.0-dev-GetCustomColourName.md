# GetCustomColourName

**Category:** [[Color Functions|Lua-API-0.0.0-dev-Colors]]

```lua
world.GetCustomColourName(which)
```

Returns the display name assigned to a custom color slot. Custom color
names are set with SetCustomColourName() and appear in the configuration
UI to help identify each slot's purpose. Returns an empty string if the
slot has no name set or if the index is out of range.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `which` | number | Custom color index 1-16 |

## Returns

**string**: Name of the custom color slot, or empty string if not set

## Example

```lua
local name = GetCustomColourName(1)
if name ~= "" then
    Note("Custom color 1 is named: " .. name)
else
    Note("Custom color 1 has no name")
end

```

## See Also

[[SetCustomColourName|Lua-API-0.0.0-dev-SetCustomColourName]], [[GetCustomColourText|Lua-API-0.0.0-dev-GetCustomColourText]], [[GetCustomColourBackground|Lua-API-0.0.0-dev-GetCustomColourBackground]]

---

*Source: `world_colors.cpp` line 775*