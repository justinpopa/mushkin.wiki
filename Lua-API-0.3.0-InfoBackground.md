# InfoBackground

**Category:** [[Output Functions|Lua-API-0.3.0-Output]]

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

[[InfoColour|Lua-API-0.3.0-InfoColour]], [[InfoClear|Lua-API-0.3.0-InfoClear]], [[ColourNameToRGB|Lua-API-0.3.0-ColourNameToRGB]]

---

*Source: `world_output.cpp` line 1286*