# ColourTell

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.ColourTell(fore, back, text, ...)
```

Displays colored text WITHOUT a trailing newline. Like ColourNote, arguments
are processed in groups of three (foreground, background, text). Use this to
build up a colorful line piece by piece.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `fore` | string|number | Foreground color for first segment |
| `back` | string|number | Background color for first segment |
| `text` | string | Text for first segment |

## Example

```lua
ColourTell("yellow", "black", "[WARNING] ")
ColourNote("white", "black", "Low health!")

```

## See Also

[[ColourNote|Lua-API-0.0.0-dev-ColourNote]], [[Tell|Lua-API-0.0.0-dev-Tell]]

---

*Source: `world_output.cpp` line 397*