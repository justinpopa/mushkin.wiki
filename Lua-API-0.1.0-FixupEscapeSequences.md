# FixupEscapeSequences

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.FixupEscapeSequences(source)
```

Converts C-style escape sequences to actual characters.
Useful when reading configuration files or processing user input
that may contain literal escape notation.

Supported escape sequences:
- \n: newline
- \r: carriage return
- \t: tab
- \a: alert (bell)
- \b: backspace
- \f: form feed
- \v: vertical tab
- \\: backslash
- \': single quote
- \": double quote
- \?: question mark
- \xhh: hex character (e.g., \x1B for ESC)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `source` | string | Text containing escape sequences |

## Returns

**string**: Text with escape sequences converted to actual characters

## Example

```lua
local text = FixupEscapeSequences("Hello\\nWorld")
Note(text)  -- Output: Hello
            --         World

-- Insert special characters
local bell = FixupEscapeSequences("\\a")  -- Bell character
local esc = FixupEscapeSequences("\\x1B[31m")  -- ANSI red

```

## See Also

[[StripANSI|Lua-API-0.1.0-StripANSI]], [[FixupHTML|Lua-API-0.1.0-FixupHTML]]

---

*Source: `world_utilities.cpp` line 1355*