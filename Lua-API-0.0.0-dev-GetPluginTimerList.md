# GetPluginTimerList

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

```lua
world.GetPluginTimerList(pluginID)
```

Returns an array of all timer names defined in a specific plugin.
Allows inspection of timers from other plugins.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | Plugin ID (GUID format) |

## Returns

**table**: Array of timer name strings, or empty table if plugin not found

## Example

```lua
local timers = GetPluginTimerList("abc12345-1234-1234-1234-123456789012")
for i, name in ipairs(timers) do
    Note("Plugin timer: " .. name)
end

```

## See Also

[[GetTimerList|Lua-API-0.0.0-dev-GetTimerList]], [[GetPluginTimerInfo|Lua-API-0.0.0-dev-GetPluginTimerInfo]], [[GetPluginTimerOption|Lua-API-0.0.0-dev-GetPluginTimerOption]], [[GetPluginList|Lua-API-0.0.0-dev-GetPluginList]]

---

*Source: `world_timers.cpp` line 1378*