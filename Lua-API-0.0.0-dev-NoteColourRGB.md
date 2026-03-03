# NoteColourRGB

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.NoteColourRGB(foreground, background)
```

Sets the note colors to specific RGB values. This switches to RGB mode
(NoteColour() will return -1). Subsequent Note() and Tell() calls will
use these colors.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `foreground` | number | Foreground color as RGB integer (0x000000 to 0xFFFFFF) |
| `background` | number | Background color as RGB integer (0x000000 to 0xFFFFFF) |

## Example

```lua
-- Set cyan text on dark blue background
NoteColourRGB(0x00FFFF, 0x000080)
Note("This is cyan on dark blue")

```

## See Also

[[NoteColourName|Lua-API-0.0.0-dev-NoteColourName]], `NoteColourFore`, `NoteColourBack`, [[SetNoteColour|Lua-API-0.0.0-dev-SetNoteColour]]

---

*Source: `world_output.cpp` line 941*