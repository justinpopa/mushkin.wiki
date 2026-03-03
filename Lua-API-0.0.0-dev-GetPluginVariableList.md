# GetPluginVariableList

**Category:** [[Plugin Functions|Lua-API-0.0.0-dev-Plugins]]

```lua
world.GetPluginVariableList(pluginID)
```

Returns a list of all variable names stored in another plugin. Use with
GetPluginVariable to iterate over a plugin's shared data.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | GUID of the plugin |

## Returns

**table**: Array of variable name strings, or empty table if plugin not found

## Example

```lua
-- List all variables in another plugin
local vars = GetPluginVariableList("abc123...")
for i, name in ipairs(vars) do
    local value = GetPluginVariable("abc123...", name)
    Note(name .. " = " .. tostring(value))
end

```

## See Also

[[GetPluginVariable|Lua-API-0.0.0-dev-GetPluginVariable]], [[GetVariableList|Lua-API-0.0.0-dev-GetVariableList]]

---

*Source: `world_plugins.cpp` line 1053*