# GetNoteColourFore

**Category:** [[Output Functions|Lua-API-0.1.0-Output]]

```lua
world.GetNoteColourFore()
```

Returns the effective note foreground color as RGB. Unlike NoteColourFore()
which returns the raw stored value, this function resolves the actual color
that would be used based on the current color mode.

Resolution rules:
- RGB mode: Returns the stored RGB foreground value
- Same color mode: Returns custom color 16 (if enabled) or default white
- Index mode: Returns the custom text color for that index

## Returns

**number**: Effective foreground color as RGB integer

## Example

```lua
-- Get the actual color that Note() would use
local actualColor = GetNoteColourFore()
ColourNote(RGBColourToName(actualColor), "black", "Same color as Note()")

```

## See Also

[[GetNoteColourBack|Lua-API-0.1.0-GetNoteColourBack]], [[NoteColourFore|Lua-API-0.1.0-NoteColourFore]], [[NoteColour|Lua-API-0.1.0-NoteColour]]

---

*Source: `world_output.cpp` line 904*