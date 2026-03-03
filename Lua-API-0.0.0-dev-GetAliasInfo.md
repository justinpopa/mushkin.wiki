# GetAliasInfo

**Category:** [[Alias Functions|Lua-API-0.0.0-dev-Aliases]]

```lua
world.GetAliasInfo(name, info_type)
```

Gets specific information about an alias using numeric info type codes.
MUSHclient-compatible function for querying individual alias properties.

Info types:
- 1: Match pattern (string)
- 2: Response/send text (string)
- 3: Script procedure name (string)
- 4: Omit from log (boolean)
- 5: Omit from output (boolean)
- 6: Enabled (boolean)
- 7: Is regexp (boolean)
- 8: Ignore case (boolean)
- 9: Expand variables (boolean)
- 10: Invocation count (number)
- 11: Times matched (number)
- 12: Is menu item (boolean)
- 13: When last matched (Unix timestamp)
- 14: Is temporary (boolean)
- 15: Is included (boolean)
- 16: Group name (string)
- 17: Variable name (string)
- 18: Send-to destination (number)
- 19: Keep evaluating (boolean)
- 20: Sequence number (number)
- 21: Echo alias (boolean)
- 22: Omit from command history (boolean)
- 23: User option (number)
- 24: Regexp match count (number)
- 25: Last matching string (string)
- 26: Currently executing script (boolean)
- 27: Has script (boolean)
- 28: Regexp error code (number)
- 29: One-shot (boolean)
- 30: Regexp execution time (number)
- 31: Regexp match attempts (number)
- 101-109: Wildcards 1-9 (string)
- 110: Wildcard 0 / entire match (string)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the alias |
| `info_type` | number | Type of information to retrieve (1-31, 101-110) |

## Returns

**varies**: Requested info, or nil if alias not found

## Example

```lua
-- Check if alias is enabled
local enabled = GetAliasInfo("heal", 6)
if enabled then
    Note("Heal alias is enabled")
end

```

```lua
-- Get wildcard from last match
local wildcard1 = GetAliasInfo("target", 101)

```

## See Also

[[GetAlias|Lua-API-0.0.0-dev-GetAlias]], [[GetAliasOption|Lua-API-0.0.0-dev-GetAliasOption]], [[SetAliasOption|Lua-API-0.0.0-dev-SetAliasOption]]

---

*Source: `world_aliases.cpp` line 483*