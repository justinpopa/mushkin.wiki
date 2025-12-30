# GetAliasWildcard

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.GetAliasWildcard(name, wildcard)
```

Returns the value of a wildcard from the last alias match.
Wildcards are captured groups from the alias's regex pattern.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Alias name (case-insensitive) |
| `wildcard` | string | Wildcard identifier: - Numeric: "0" (full match), "1", "2", ... (capture groups) - Named: Named capture group name |

## Returns

**string|nil**: Wildcard value, or nil if alias/wildcard not found

## Example

```lua
-- Alias pattern: "^cast (\w+) (?:at |on )?(.*)$"
-- Later retrieve values
local spell = GetAliasWildcard("cast_alias", "1")
local target = GetAliasWildcard("cast_alias", "2")
Note("Casting " .. spell .. " at " .. target)

```

## See Also

[[GetTriggerWildcard|Lua-API-0.1.0-GetTriggerWildcard]], [[AddAlias|Lua-API-0.1.0-AddAlias]]

---

*Source: `world_utilities.cpp` line 2391*