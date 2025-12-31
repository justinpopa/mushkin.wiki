# NoteStyle

**Category:** [[Output Functions|Lua-API-0.3.0-Output]]

```lua
world.NoteStyle(style)
```

Sets the text style for subsequent Note() and Tell() output. Styles can be
combined by adding the values together.

Style values (can be combined):
- 0: Normal (no special styling)
- 1: Bold/highlight
- 2: Underline
- 4: Blink/italic
- 8: Inverse (swap foreground/background)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `style` | number | Style flags (0-15, bitwise OR of style values) |

## Example

```lua
NoteStyle(1)  -- Bold
Note("Bold text")
NoteStyle(3)  -- Bold + Underline (1 + 2)
Note("Bold and underlined")
NoteStyle(0)  -- Reset to normal

```

## See Also

[[GetNoteStyle|Lua-API-0.3.0-GetNoteStyle]], [[ColourNote|Lua-API-0.3.0-ColourNote]]

---

*Source: `world_output.cpp` line 1111*