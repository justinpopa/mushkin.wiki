# GetTimerOption

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

```lua
world.GetTimerOption(name, optionName)
```

Gets a timer option value using named option strings.
More readable alternative to GetTimerInfo's numeric codes.

Numeric options: hour, minute, second, send_to, offset_hour,
offset_minute, offset_second, user
Boolean options: enabled, at_time, one_shot, temporary,
active_when_closed, omit_from_output, omit_from_log
String options: script, send, group, variable

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the timer |
| `optionName` | string | Name of the option (case-insensitive) |

## Returns

**varies**: Option value, or nil if timer/option not found

## Example

```lua
-- Check if timer is enabled
if GetTimerOption("keepalive", "enabled") then
    Note("Keepalive timer is active")
end

```

## See Also

[[SetTimerOption|Lua-API-0.0.0-dev-SetTimerOption]], [[GetTimerInfo|Lua-API-0.0.0-dev-GetTimerInfo]], [[GetTimer|Lua-API-0.0.0-dev-GetTimer]]

---

*Source: `world_timers.cpp` line 1127*