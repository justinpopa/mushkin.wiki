# DeleteAlias

**Category:** [[Alias Functions|Lua-API-0.3.0-Aliases]]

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

[[AddAlias|Lua-API-0.3.0-AddAlias]], [[DeleteAliasGroup|Lua-API-0.3.0-DeleteAliasGroup]], [[DeleteTemporaryAliases|Lua-API-0.3.0-DeleteTemporaryAliases]], [[IsAlias|Lua-API-0.3.0-IsAlias]]

---

*Source: `world_aliases.cpp` line 166*