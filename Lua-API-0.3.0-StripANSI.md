# StripANSI

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.StripANSI(message)
```

Strips ANSI escape sequences from text. Removes ESC[...m sequences
commonly used for colors and formatting in MUD output.

Useful for logging, searching, or processing MUD text without formatting.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `message` | string | Text containing ANSI escape codes |

## Returns

**string**: Text with all ANSI codes removed

## Example

```lua
-- Strip colors from MUD output for logging
local raw_text = "\27[31mYou are hurt!\27[0m"
local clean = StripANSI(raw_text)
Note(clean)  -- Output: "You are hurt!"

-- Process text for pattern matching
function OnTriggerMatch(name, line, wildcards)
    local clean_line = StripANSI(line)
    -- Now pattern match without color codes
end

```

## See Also

[[FixupEscapeSequences|Lua-API-0.3.0-FixupEscapeSequences]], [[FixupHTML|Lua-API-0.3.0-FixupHTML]]

---

*Source: `world_utilities.cpp` line 1282*