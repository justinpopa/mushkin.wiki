# DeleteTemporaryAliases

**Category:** [[Alias Functions|Lua-API-0.0.0-dev-Aliases]]

```lua
world.DeleteTemporaryAliases()
```

Deletes all aliases that were created with the eTemporary flag.
Temporary aliases are normally deleted when the world closes, but
this allows manual cleanup at any time.

## Returns

**number**: Count of aliases deleted

## Example

```lua
-- Clean up temporary aliases
local count = DeleteTemporaryAliases()
Note("Removed " .. count .. " temporary aliases")

```

## See Also

[[DeleteAlias|Lua-API-0.0.0-dev-DeleteAlias]], [[DeleteAliasGroup|Lua-API-0.0.0-dev-DeleteAliasGroup]], [[AddAlias|Lua-API-0.0.0-dev-AddAlias]]

---

*Source: `world_aliases.cpp` line 1080*