# NoteColour

**Category:** [[Output Functions|Lua-API-0.1.0-Output]]

```lua
world.NoteColour()
```

Returns the current note color mode as an index. Note colors are used by
Note() and Tell() functions when no explicit color is specified.

## Returns

**number**: Color index:
  - -1: RGB mode (use NoteColourFore/NoteColourBack for actual values)
  - 0: Same color mode (use default text color)
  - 1-16: Custom color index

## Example

```lua
local colorMode = NoteColour()
if colorMode == -1 then
    print("Using RGB colors: " .. NoteColourFore())
elseif colorMode == 0 then
    print("Using default colors")
else
    print("Using custom color " .. colorMode)
end

```

## See Also

[[NoteColourFore|Lua-API-0.1.0-NoteColourFore]], [[NoteColourBack|Lua-API-0.1.0-NoteColourBack]], [[NoteColourRGB|Lua-API-0.1.0-NoteColourRGB]], [[SetNoteColour|Lua-API-0.1.0-SetNoteColour]]

---

*Source: `world_output.cpp` line 760*