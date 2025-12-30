# GetNoteStyle

**Category:** [[Output Functions|Lua-API-0.1.0-Output]]

```lua
world.GetNoteStyle()
```

Returns the current note text style as a bitfield. See NoteStyle() for
the meaning of each bit.

## Returns

**number**: Current style flags (0-15)

## Example

```lua
local style = GetNoteStyle()
if (style % 2) == 1 then  -- Check bit 0
    print("Bold is enabled")
end

```

## See Also

[[NoteStyle|Lua-API-0.1.0-NoteStyle]]

---

*Source: `world_output.cpp` line 1146*