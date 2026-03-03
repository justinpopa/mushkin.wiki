# AnsiNote

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.AnsiNote(text)
```

Displays text containing ANSI escape codes in the output window, interpreting
the codes to produce colored output. Supports standard ANSI SGR (Select Graphic
Rendition) codes for colors and text styles.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | Text with embedded ANSI escape sequences |

## Example

```lua
AnsiNote("\027[1;31mRed bold text\027[0m normal text")

```

```lua
-- Using ANSI() helper
AnsiNote(ANSI(1,32) .. "Green!" .. ANSI(0))

```

## See Also

[[ANSI|Lua-API-0.0.0-dev-ANSI]], [[Note|Lua-API-0.0.0-dev-Note]], [[ColourNote|Lua-API-0.0.0-dev-ColourNote]]

---

*Source: `world_output.cpp` line 167*