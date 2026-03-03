# InfoBackground

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.InfoBackground(name)
```

Sets the info bar background color by name. Supports standard color names
like "black", "white", "darkblue", etc.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Color name (e.g., "black", "white", "navy") |

## Example

```lua
InfoClear()
InfoBackground("darkblue")
InfoColour("white")
Info("Status Bar")

```

## See Also

[[InfoColour|Lua-API-0.0.0-dev-InfoColour]], [[InfoClear|Lua-API-0.0.0-dev-InfoClear]], [[ColourNameToRGB|Lua-API-0.0.0-dev-ColourNameToRGB]]

---

*Source: `world_output.cpp` line 1376*