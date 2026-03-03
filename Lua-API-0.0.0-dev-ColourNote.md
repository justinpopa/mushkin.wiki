# ColourNote

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.ColourNote(fore, back, text, ...)
```

Displays colored text followed by a newline. Arguments are processed in groups
of three: (foreground, background, text). This allows multiple color segments
on one line.

Colors can be specified as:
- Color name: "red", "blue", "yellow", etc.
- RGB string: "#FF0000" or "FF0000"
- RGB number: 0xFF0000 or 16711680

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `fore` | string|number | Foreground color for first segment |
| `back` | string|number | Background color for first segment |
| `text` | string | Text for first segment |

## Example

```lua
ColourNote("red", "black", "Error: ", "white", "black", "File not found")

```

```lua
-- Single colored message
ColourNote("lime", "", "Success!")

```

## See Also

[[ColourTell|Lua-API-0.0.0-dev-ColourTell]], [[Note|Lua-API-0.0.0-dev-Note]], [[ColourNameToRGB|Lua-API-0.0.0-dev-ColourNameToRGB]]

---

*Source: `world_output.cpp` line 37*