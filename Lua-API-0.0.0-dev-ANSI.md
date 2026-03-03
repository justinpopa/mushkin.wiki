# ANSI

**Category:** [[Output Functions|Lua-API-0.0.0-dev-Output]]

```lua
world.ANSI(code, ...)
```

Generates an ANSI escape sequence string for the given code(s). Use this to
create colored strings that can be processed by AnsiNote or sent to the MUD.

Common ANSI codes:
- 0: Reset all attributes
- 1: Bold/bright
- 30-37: Foreground colors (black, red, green, yellow, blue, magenta, cyan, white)
- 40-47: Background colors
- 90-97: Bright foreground colors

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `code` | number | First ANSI code |

## Returns

**string**: ANSI escape sequence (e.g., "\027[1;37m")

## Example

```lua
local bold_white = ANSI(1, 37)
local reset = ANSI(0)
AnsiNote(bold_white .. "Important!" .. reset .. " Normal text")

```

## See Also

[[AnsiNote|Lua-API-0.0.0-dev-AnsiNote]]

---

*Source: `world_output.cpp` line 124*