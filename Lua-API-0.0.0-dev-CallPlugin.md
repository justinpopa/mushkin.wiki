# CallPlugin

**Category:** [[Plugin Functions|Lua-API-0.0.0-dev-Plugins]]

```lua
world.CallPlugin(pluginID, routine, ...)
```

Calls a function in another plugin's Lua environment. Enables cross-plugin
communication for modular plugin architectures.

Only simple types can be passed: nil, boolean, number, and string. Tables
and functions cannot be transferred between plugin states.

Supports nested function names (e.g., "module.submodule.func").

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | Target plugin's GUID |
| `routine` | string | Function name to call (supports dot notation) |

## Returns

**number**: Error code as first value:
  - eOK (0): Success, followed by function return values
  - eNoSuchPlugin (30030): Plugin not installed
  - ePluginDisabled (30031): Plugin is disabled
  - eNoSuchRoutine (30032): Function not found or empty name
  - eBadParameter (30001): Cannot pass argument type (tables, functions)
  - eErrorCallingPluginRoutine (30033): Runtime error (3rd return has Lua error)

## Example

```lua
-- Call a function in another plugin
local status, result = CallPlugin("abc123...", "GetStatus")
if status == 0 then
    Note("Status: " .. tostring(result))
end

```

```lua
-- Call nested function with arguments
local status, x, y = CallPlugin("abc123...", "map.GetPosition", "player")

```

## See Also

[[GetPluginInfo|Lua-API-0.0.0-dev-GetPluginInfo]], [[BroadcastPlugin|Lua-API-0.0.0-dev-BroadcastPlugin]], [[PluginSupports|Lua-API-0.0.0-dev-PluginSupports]]

---

*Source: `world_plugins.cpp` line 38*