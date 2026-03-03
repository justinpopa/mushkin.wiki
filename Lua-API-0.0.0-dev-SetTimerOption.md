# SetTimerOption

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

```lua
world.SetTimerOption(name, optionName, value)
```

Sets a timer option value using named option strings.
Changes take effect immediately. Time-related changes recalculate fire time.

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
| `value` | varies | New value for the option |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eTimerNotFound: No timer with this name
  - eTimeInvalid: Invalid time value

## Example

```lua
-- Change timer interval to 60 seconds
SetTimerOption("keepalive", "second", 60)

```

```lua
-- Update the text to send
SetTimerOption("keepalive", "send", "score")

```

## See Also

[[GetTimerOption|Lua-API-0.0.0-dev-GetTimerOption]], [[EnableTimer|Lua-API-0.0.0-dev-EnableTimer]], [[ResetTimer|Lua-API-0.0.0-dev-ResetTimer]]

---

*Source: `world_timers.cpp` line 1234*