# EnableAlias

**Category:** [[Alias Functions|Lua-API-0.0.0-dev-Aliases]]

```lua
world.EnableAlias(name, enabled)
```

Enables or disables an alias without deleting it. Disabled aliases
remain in memory but won't match user input until re-enabled.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the alias to enable/disable |
| `enabled` | boolean | True to enable, false to disable |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eAliasNotFound: No alias with this name exists

## Example

```lua
-- Disable combat aliases when not fighting
EnableAlias("attack", false)

```

```lua
-- Re-enable when combat starts
EnableAlias("attack", true)

```

## See Also

[[AddAlias|Lua-API-0.0.0-dev-AddAlias]], [[EnableAliasGroup|Lua-API-0.0.0-dev-EnableAliasGroup]], [[GetAliasInfo|Lua-API-0.0.0-dev-GetAliasInfo]]

---

*Source: `world_aliases.cpp` line 445*