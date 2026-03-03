# EnableAliasGroup

**Category:** [[Alias Functions|Lua-API-0.0.0-dev-Aliases]]

```lua
world.EnableAliasGroup(groupName, enabled)
```

Enables or disables all aliases that belong to a named group.
Groups provide a way to organize related aliases and control them together.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `groupName` | string | Name of the alias group |
| `enabled` | boolean | True to enable all, false to disable all |

## Returns

**number**: Count of aliases affected

## Example

```lua
-- Disable all combat aliases
local count = EnableAliasGroup("combat", false)
Note("Disabled " .. count .. " combat aliases")

```

```lua
-- Enable all aliases in the "movement" group
EnableAliasGroup("movement", true)

```

## See Also

[[EnableAlias|Lua-API-0.0.0-dev-EnableAlias]], [[DeleteAliasGroup|Lua-API-0.0.0-dev-DeleteAliasGroup]], [[SetAliasOption|Lua-API-0.0.0-dev-SetAliasOption]]

---

*Source: `world_aliases.cpp` line 971*