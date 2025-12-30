# InfoColour

**Category:** [[Output Functions|Lua-API-0.1.0-Output]]

```lua
world.InfoColour(name)
```

Sets the info bar text color by name. Supports standard color names
like "red", "blue", "darkgreen", etc.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Color name (e.g., "red", "blue", "yellow") |

## Example

```lua
InfoClear()
InfoColour("red")
Info("WARNING: Low health!")

```

## See Also

[[InfoBackground|Lua-API-0.1.0-InfoBackground]], [[InfoClear|Lua-API-0.1.0-InfoClear]], [[ColourNameToRGB|Lua-API-0.1.0-ColourNameToRGB]]

---

*Source: `world_output.cpp` line 1258*