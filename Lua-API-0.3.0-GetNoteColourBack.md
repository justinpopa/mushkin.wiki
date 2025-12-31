# GetNoteColourBack

**Category:** [[Output Functions|Lua-API-0.3.0-Output]]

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

[[GetNoteColourFore|Lua-API-0.3.0-GetNoteColourFore]], [[NoteColourBack|Lua-API-0.3.0-NoteColourBack]], [[NoteColour|Lua-API-0.3.0-NoteColour]]

---

*Source: `world_output.cpp` line 948*