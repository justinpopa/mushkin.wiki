# Replace

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.Replace(source, search_for, replace_with, multiple)
```

Replaces occurrences of a substring with another string.
Case-sensitive matching.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `source` | string | The source string to search |
| `search_for` | string | The string to search for |
| `replace_with` | string | The replacement string |
| `multiple` | boolean, optional | true to replace all occurrences, false to replace only the first. Default: false |

## Returns

**string**: The modified string

## Example

```lua
-- Replace first occurrence
local text = Replace("hello hello", "hello", "hi")
Note(text)  -- Output: "hi hello"

-- Replace all occurrences
local text = Replace("hello hello", "hello", "hi", true)
Note(text)  -- Output: "hi hi"

-- Clean up MUD output
local clean = Replace(line, "  ", " ", true)  -- Remove double spaces

```

## See Also

`string.gsub`

---

*Source: `world_utilities.cpp` line 1918*