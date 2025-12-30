# MakeRegularExpression

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.MakeRegularExpression(text)
```

Converts literal text to a regular expression by escaping special
regex metacharacters. The result anchors the pattern to match the
entire line (adds ^ at start and $ at end).

Escapes: . * + ? ^ $ { } [ ] ( ) | \

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | Literal text to convert |

## Returns

**string**: Regular expression pattern with escaped metacharacters

## Example

```lua
-- User wants to match literal "[HP: 100]"
local literal = "[HP: 100]"
local pattern = MakeRegularExpression(literal)
Note(pattern)  -- Output: ^\[HP: 100\]$

-- Use escaped pattern in trigger
local userText = GetVariable("match_text")
AddTrigger("user_match", MakeRegularExpression(userText), ...)

```

## See Also

[[AddTrigger|Lua-API-0.1.0-AddTrigger]], [[AddAlias|Lua-API-0.1.0-AddAlias]]

---

*Source: `world_utilities.cpp` line 1539*