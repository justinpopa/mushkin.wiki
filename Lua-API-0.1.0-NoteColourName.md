# NoteColourName

**Category:** [[Output Functions|Lua-API-0.1.0-Output]]

```lua
world.NoteColourName(foreground, background)
```

Sets the note colors by color name. This switches to RGB mode and converts
the named colors to their RGB equivalents. Supports standard color names
like "red", "blue", "yellow", etc.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `foreground` | string | Foreground color name (e.g., "red", "cyan", "white") |
| `background` | string | Background color name (e.g., "black", "blue") |

## Example

```lua
NoteColourName("yellow", "black")
Note("Warning message in yellow")

```

## See Also

[[NoteColourRGB|Lua-API-0.1.0-NoteColourRGB]], [[ColourNameToRGB|Lua-API-0.1.0-ColourNameToRGB]], [[SetNoteColour|Lua-API-0.1.0-SetNoteColour]]

---

*Source: `world_output.cpp` line 871*