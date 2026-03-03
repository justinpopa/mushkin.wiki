# GetPluginTimerOption

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

```lua
world.GetPluginTimerOption(pluginID, timerName, optionName)
```

Gets an option value for a timer in another plugin.
Uses the same option names as GetTimerOption.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | Plugin ID (GUID format) |
| `timerName` | string | Name of the timer in the plugin |
| `optionName` | string | Option name (see GetTimerOption for valid names) |

## Returns

**varies**: Option value, or nil if plugin/timer not found

## Example

```lua
local enabled = GetPluginTimerOption(pluginID, "keepalive", "enabled")

```

## See Also

[[GetTimerOption|Lua-API-0.0.0-dev-GetTimerOption]], [[GetPluginTimerList|Lua-API-0.0.0-dev-GetPluginTimerList]], [[GetPluginTimerInfo|Lua-API-0.0.0-dev-GetPluginTimerInfo]]

---

*Source: `world_timers.cpp` line 1472*