# SetNoteColour

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.SetNoteColour(colour)
```

Sets the note color by index, switching out of RGB mode. Use this to select
from the 16 custom colors defined in world settings, or to use the default
"same color" mode.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `colour` | number | Color index: - 0: Same color mode (use default text color) - 1-16: Custom color index from world settings |

## Example

```lua
SetNoteColour(1)  -- Use custom color 1
Note("This uses custom color 1")
SetNoteColour(0)  -- Reset to default

```

## See Also

[[NoteColour|Lua-API-0.0.0-dev-NoteColour]], [[NoteColourRGB|Lua-API-0.0.0-dev-NoteColourRGB]], [[NoteColourName|Lua-API-0.0.0-dev-NoteColourName]]

---

*Source: `world_output.cpp` line 1087*