# GetAlias

**Category:** [[Alias Functions|Lua-API-0.0.0-dev-Aliases]]

```lua
world.GetAlias(name)
```

Retrieves complete details about an alias including its pattern,
response text, flags, and script name. Returns multiple values.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the alias to retrieve |

## Returns

**number, string, string, number, string**: Multiple values:
  1. Error code (eOK on success, eAliasNotFound if not found)
  2. Match pattern (the regex or text pattern)
  3. Response text (what gets sent when matched)
  4. Flags (bitwise OR of alias flags)
  5. Script name (function to call, empty if none)

## Example

```lua
local code, match, response, flags, script = GetAlias("heal")
if code == eOK then
    Note("Pattern: " .. match)
    Note("Response: " .. response)
end

```

## See Also

[[AddAlias|Lua-API-0.0.0-dev-AddAlias]], [[GetAliasInfo|Lua-API-0.0.0-dev-GetAliasInfo]], [[GetAliasOption|Lua-API-0.0.0-dev-GetAliasOption]], [[IsAlias|Lua-API-0.0.0-dev-IsAlias]]

---

*Source: `world_aliases.cpp` line 389*