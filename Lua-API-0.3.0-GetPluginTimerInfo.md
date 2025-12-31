# GetPluginTimerInfo

**Category:** [[Timer Functions|Lua-API-0.3.0-Timers]]

```lua
world.GetPluginTimerInfo(pluginID, timerName, infoType)
```

Gets specific information about a timer in another plugin.
Uses the same info type codes as GetTimerInfo.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | Plugin ID (GUID format) |
| `timerName` | string | Name of the timer in the plugin |
| `infoType` | number | Type of information to retrieve (see GetTimerInfo) |

## Returns

**varies**: Requested info, or nil if plugin/timer not found

## Example

```lua
-- Check if a plugin's timer is enabled
local enabled = GetPluginTimerInfo(pluginID, "keepalive", 7)

```

## See Also

[[GetTimerInfo|Lua-API-0.3.0-GetTimerInfo]], [[GetPluginTimerList|Lua-API-0.3.0-GetPluginTimerList]], [[GetPluginTimerOption|Lua-API-0.3.0-GetPluginTimerOption]]

---

*Source: `world_timers.cpp` line 1435*