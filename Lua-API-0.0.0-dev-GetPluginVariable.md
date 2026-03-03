# GetPluginVariable

**Category:** [[Plugin Functions|Lua-API-0.0.0-dev-Plugins]]

```lua
world.GetPluginVariable(pluginID, variableName)
```

Retrieves a variable's value from another plugin's variable storage. This
allows plugins to share data without direct function calls.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | GUID of the plugin to read from |
| `variableName` | string | Name of the variable to retrieve |

## Returns

**string**: Variable value, or nil if not found or plugin doesn't exist

## Example

```lua
-- Read a value from another plugin
local mapPlugin = "abc123..."
local currentRoom = GetPluginVariable(mapPlugin, "current_room")
if currentRoom then
    Note("You are in: " .. currentRoom)
end

```

## See Also

[[GetPluginVariableList|Lua-API-0.0.0-dev-GetPluginVariableList]], [[GetVariable|Lua-API-0.0.0-dev-GetVariable]], [[CallPlugin|Lua-API-0.0.0-dev-CallPlugin]]

---

*Source: `world_plugins.cpp` line 1004*