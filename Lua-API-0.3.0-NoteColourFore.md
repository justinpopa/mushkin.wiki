# NoteColourFore

**Category:** [[Output Functions|Lua-API-0.3.0-Output]]

```lua
world.NoteColourFore()
```

Returns the raw note foreground color as an RGB integer. This is the color
stored in settings, not necessarily the effective color (see GetNoteColourFore
for the effective color).

## Returns

**number**: RGB color value (0x000000 to 0xFFFFFF)

## Example

```lua
local fore = NoteColourFore()
print(string.format("Foreground: #%06X", fore))

```

## See Also

[[NoteColourBack|Lua-API-0.3.0-NoteColourBack]], [[GetNoteColourFore|Lua-API-0.3.0-GetNoteColourFore]], [[NoteColourRGB|Lua-API-0.3.0-NoteColourRGB]]

---

*Source: `world_output.cpp` line 797*