# SetNoteColourFore

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.SetNoteColourFore(rgb)
```

Sets the note foreground color to a specific RGB value. This automatically
enables RGB mode. If not already in RGB mode, the current background color
is preserved by converting it from the index-based color.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `rgb` | number | Foreground color as RGB integer (0x000000 to 0xFFFFFF) |

## Example

```lua
-- Set just the foreground, keep existing background
SetNoteColourFore(0xFF0000)  -- Red foreground
Note("Red text on current background")

```

## See Also

[[SetNoteColourBack|Lua-API-0.0.0-dev-SetNoteColourBack]], [[NoteColourRGB|Lua-API-0.0.0-dev-NoteColourRGB]], [[GetNoteColourFore|Lua-API-0.0.0-dev-GetNoteColourFore]]

---

*Source: `world_output.cpp` line 1120*