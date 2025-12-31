# GetStyleInfo

**Category:** [[Output Functions|Lua-API-0.3.0-Output]]

```lua
world.GetStyleInfo(line_number, style_number, info_type)
```

Returns information about a specific style run within a line. A "style run"
is a contiguous segment of text with the same formatting (color, bold, etc.).
Use GetLineInfo(line, 11) to get the count of style runs on a line.

Info types:
- 1: Text content of this style run (string)
- 2: Length of style run in characters (number)
- 3: Starting column of style, 1-based (number)
- 4: Action type: 0=none, 1=send to MUD, 2=hyperlink, 3=prompt (number)
- 5: Action string (what to send/open when clicked) (string)
- 6: Hint/tooltip text (string)
- 7: MXP variable name to set (string)
- 8: True if bold (boolean)
- 9: True if underlined (boolean)
- 10: True if blinking/italic (boolean)
- 11: True if inverse video (boolean)
- 12: True if modified by a trigger (boolean)
- 13: True if start of an MXP tag (boolean)
- 14: Foreground (text) color as RGB integer (number)
- 15: Background color as RGB integer (number)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `line_number` | number | Line number in output buffer (1-based) |
| `style_number` | number | Style run index within the line (1-based) |
| `info_type` | number | Type of information to retrieve (1-15) |

## Returns

**nil**: If line/style number is out of range or info_type is invalid

## Example

```lua
-- Iterate through all style runs on a line
local styleCount = GetLineInfo(lineNum, 11)
for i = 1, styleCount do
    local text = GetStyleInfo(lineNum, i, 1)
    local fore = GetStyleInfo(lineNum, i, 14)
    print(string.format("Style %d: '%s' color=#%06X", i, text, fore))
end

```

## See Also

[[GetLineInfo|Lua-API-0.3.0-GetLineInfo]], [[GetRecentLines|Lua-API-0.3.0-GetRecentLines]]

---

*Source: `world_output.cpp` line 545*