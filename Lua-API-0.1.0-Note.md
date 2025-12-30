# Note

**Category:** [[Output Functions|Lua-API-0.1.0-Output]]

```lua
world.Note(text, ...)
```

Displays text in the output window followed by a newline. Multiple arguments
are concatenated together. Uses the current note colors (set via NoteColour*
functions) or defaults to white on black.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | Text to display (multiple args are concatenated) |

## Example

```lua
Note("Hello, world!")
Note("HP: ", hp, " / ", max_hp)  -- concatenates all arguments

```

## See Also

[[Tell|Lua-API-0.1.0-Tell]], [[ColourNote|Lua-API-0.1.0-ColourNote]], [[NoteColourRGB|Lua-API-0.1.0-NoteColourRGB]]

---

*Source: `world_output.cpp` line 10*