# EditDistance

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.EditDistance(source, target)
```

Calculates the Damerau-Levenshtein edit distance between two strings.
This is the minimum number of single-character edits (insertions,
deletions, substitutions, or transpositions) needed to transform
one string into another.

Useful for fuzzy string matching, spell checking, and finding
similar commands or names.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `source` | string | First string to compare |
| `target` | string | Second string to compare |

## Returns

**number**: Number of edits needed (0 if identical)
  Note: Only first 20 characters are compared for performance.

## Example

```lua
-- Check similarity
local dist = EditDistance("hello", "hallo")
Note("Distance: " .. dist)  -- Output: 1

-- Find closest match to user input
local commands = {"attack", "cast", "look", "inventory"}
local input = "atack"  -- typo
local closest, minDist = nil, 999
for _, cmd in ipairs(commands) do
    local d = EditDistance(input, cmd)
    if d < minDist then
        closest, minDist = cmd, d
    end
end
Note("Did you mean: " .. closest)  -- Output: attack

```

## See Also

[[utils.md5|Lua-API-0.3.0-utils-md5]], [[utils.sha256|Lua-API-0.3.0-utils-sha256]]

---

*Source: `world_utilities.cpp` line 783*