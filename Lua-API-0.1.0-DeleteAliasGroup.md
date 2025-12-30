# DeleteAliasGroup

**Category:** [[Alias Functions|Lua-API-0.1.0-Aliases]]

```lua
world.DeleteAliasGroup(groupName)
```

Permanently deletes all aliases that belong to a named group.
Useful for cleaning up related aliases together.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `groupName` | string | Name of the alias group |

## Returns

**number**: Count of aliases deleted

## Example

```lua
-- Remove all combat aliases
local count = DeleteAliasGroup("combat")
Note("Deleted " .. count .. " combat aliases")

```

## See Also

[[DeleteAlias|Lua-API-0.1.0-DeleteAlias]], [[DeleteTemporaryAliases|Lua-API-0.1.0-DeleteTemporaryAliases]], [[EnableAliasGroup|Lua-API-0.1.0-EnableAliasGroup]]

---

*Source: `world_aliases.cpp` line 1168*