# NoteColourBack

**Category:** [[Output Functions|Lua-API-0.3.0-Output]]

```lua
world.NoteColourBack()
```

Returns the raw note background color as an RGB integer. This is the color
stored in settings, not necessarily the effective color (see GetNoteColourBack
for the effective color).

## Returns

**number**: RGB color value (0x000000 to 0xFFFFFF)

## Example

```lua
local back = NoteColourBack()
print(string.format("Background: #%06X", back))

```

## See Also

[[NoteColourFore|Lua-API-0.3.0-NoteColourFore]], [[GetNoteColourBack|Lua-API-0.3.0-GetNoteColourBack]], [[NoteColourRGB|Lua-API-0.3.0-NoteColourRGB]]

---

*Source: `world_output.cpp` line 819*