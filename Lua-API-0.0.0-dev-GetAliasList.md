# GetAliasList

**Category:** [[Alias Functions|Lua-API-0.0.0-dev-Aliases]]

```lua
world.GetAliasList()
```

Returns an array of all alias names defined in the current world.
Useful for iterating over all aliases or checking what aliases exist.

## Returns

**table**: Array of alias name strings, or empty table if no aliases

## Example

```lua
local aliases = GetAliasList()
Note("Found " .. #aliases .. " aliases:")
for i, name in ipairs(aliases) do
    Note("  " .. name)
end

```

## See Also

[[GetAlias|Lua-API-0.0.0-dev-GetAlias]], [[GetAliasInfo|Lua-API-0.0.0-dev-GetAliasInfo]], [[IsAlias|Lua-API-0.0.0-dev-IsAlias]], [[GetPluginAliasList|Lua-API-0.0.0-dev-GetPluginAliasList]]

---

*Source: `world_aliases.cpp` line 555*