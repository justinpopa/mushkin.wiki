# GetPluginTimerOption

**Category:** [[Timer Functions|Lua-API-0.1.0-Timers]]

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

[[GetTimerOption|Lua-API-0.1.0-GetTimerOption]], [[GetPluginTimerList|Lua-API-0.1.0-GetPluginTimerList]], [[GetPluginTimerInfo|Lua-API-0.1.0-GetPluginTimerInfo]]

---

*Source: `world_timers.cpp` line 1628*