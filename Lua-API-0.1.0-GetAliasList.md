# GetAliasList

**Category:** [[Alias Functions|Lua-API-0.1.0-Aliases]]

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

[[GetAlias|Lua-API-0.1.0-GetAlias]], [[GetAliasInfo|Lua-API-0.1.0-GetAliasInfo]], [[IsAlias|Lua-API-0.1.0-IsAlias]], [[GetPluginAliasList|Lua-API-0.1.0-GetPluginAliasList]]

---

*Source: `world_aliases.cpp` line 560*