# GetLineInfo

**Category:** [[Output Functions|Lua-API-0.1.0-Output]]

```lua
world.GetLineInfo(line_number, info_type)
```

Returns information about a specific line in the output buffer. Use this
to inspect line content, metadata, and styling for triggers, logging, or
display purposes.

Info types:
- 1: Text content of the line (string)
- 2: Length of text in characters (number)
- 3: True if line ends with newline (hard return), false if wrapped (boolean)
- 4: True if line was from world.Note() or script output (boolean)
- 5: True if line was player input (boolean)
- 6: True if line is marked for logging (boolean)
- 7: True if line is bookmarked (boolean)
- 8: True if line is a horizontal rule (boolean)
- 9: Date/time line arrived as Unix timestamp (number - seconds since epoch)
- 10: Actual line number in session (number)
- 11: Count of style runs on the line (number)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `line_number` | number | Line number in output buffer (1-based) |
| `info_type` | number | Type of information to retrieve (1-11) |

## Returns

**nil**: If line number is out of range or info_type is invalid

## Example

```lua
-- Get the text of the last line
local lineCount = GetInfo(212)  -- total lines
local text = GetLineInfo(lineCount, 1)
print("Last line: " .. text)

```

```lua
-- Check if a line was player input
if GetLineInfo(lineNum, 5) then
    print("This was something you typed")
end

```

## See Also

[[GetStyleInfo|Lua-API-0.1.0-GetStyleInfo]], [[GetRecentLines|Lua-API-0.1.0-GetRecentLines]]

---

*Source: `world_output.cpp` line 443*