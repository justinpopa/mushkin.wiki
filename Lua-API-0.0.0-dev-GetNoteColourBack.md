# GetNoteColourBack

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.GetNoteColourBack()
```

Returns the effective note background color as RGB. Unlike NoteColourBack()
which returns the raw stored value, this function resolves the actual color
that would be used based on the current color mode.

Resolution rules:
- RGB mode: Returns the stored RGB background value
- Same color mode: Returns custom color 16 background (if enabled) or default black
- Index mode: Returns the custom background color for that index

## Returns

**number**: Effective background color as RGB integer

## Example

```lua
local backColor = GetNoteColourBack()
print(string.format("Note background: #%06X", backColor))

```

## See Also

[[GetNoteColourFore|Lua-API-0.0.0-dev-GetNoteColourFore]], `NoteColourBack`, [[NoteColour|Lua-API-0.0.0-dev-NoteColour]]

---

*Source: `world_output.cpp` line 1045*