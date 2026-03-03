# DeleteAlias

**Category:** [[Alias Functions|Lua-API-0.0.0-dev-Aliases]]

```lua
world.DeleteAlias(name)
```

Permanently removes an alias from the world. The alias will no longer
match user input after deletion.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the alias to delete |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eAliasNotFound: No alias with this name exists

## Example

```lua
-- Remove an alias when no longer needed
DeleteAlias("target")

```

## See Also

[[AddAlias|Lua-API-0.0.0-dev-AddAlias]], [[DeleteAliasGroup|Lua-API-0.0.0-dev-DeleteAliasGroup]], [[DeleteTemporaryAliases|Lua-API-0.0.0-dev-DeleteTemporaryAliases]], [[IsAlias|Lua-API-0.0.0-dev-IsAlias]]

---

*Source: `world_aliases.cpp` line 318*