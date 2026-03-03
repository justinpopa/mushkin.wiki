# SetNoteColourBack

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.SetNoteColourBack(rgb)
```

Sets the note background color to a specific RGB value. This automatically
enables RGB mode. If not already in RGB mode, the current foreground color
is preserved by converting it from the index-based color.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `rgb` | number | Background color as RGB integer (0x000000 to 0xFFFFFF) |

## Example

```lua
-- Set just the background, keep existing foreground
SetNoteColourBack(0x000080)  -- Dark blue background
Note("Current text color on dark blue")

```

## See Also

[[SetNoteColourFore|Lua-API-0.0.0-dev-SetNoteColourFore]], [[NoteColourRGB|Lua-API-0.0.0-dev-NoteColourRGB]], [[GetNoteColourBack|Lua-API-0.0.0-dev-GetNoteColourBack]]

---

*Source: `world_output.cpp` line 1164*