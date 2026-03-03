# GetPluginList

**Category:** [[Plugin Functions|Lua-API-0.0.0-dev-Plugins]]

```lua
world.GetPluginList()
```

Returns a list of all installed plugin GUIDs. Use with GetPluginInfo to
enumerate and inspect all plugins in the world.

## Returns

**table**: Array of plugin GUID strings (may be empty if no plugins)

## Example

```lua
local plugins = GetPluginList()
for i, id in ipairs(plugins) do
    local name = GetPluginInfo(id, 1)  -- 1 = name
    Note(i .. ": " .. name .. " (" .. id .. ")")
end

```

## See Also

[[GetPluginInfo|Lua-API-0.0.0-dev-GetPluginInfo]], [[IsPluginInstalled|Lua-API-0.0.0-dev-IsPluginInstalled]]

---

*Source: `world_plugins.cpp` line 323*