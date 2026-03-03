# AddTimer

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

```lua
world.AddTimer(name, hour, minute, second, text, flags, scriptName)
```

Creates a new timer that fires after an interval or at a specific time.
Timers can send commands, display notes, or execute scripts.

Timer types:
- Interval: Fires every hour:minute:second (default)
- At-time: Fires once daily at hour:minute:second (set eTimerAtTime flag)

Flag values (combine with bitwise OR):
- eTimerEnabled (1): Timer is active
- eTimerAtTime (2): Fire at specific time instead of interval
- eTimerOneShot (4): Delete after firing once
- eTimerTemporary (16): Delete when world closes
- eTimerActiveWhenClosed (32): Fire even when world is closed
- eTimerReplace (1024): Replace existing timer with same name
- eTimerSpeedWalk (8192): Treat text as speedwalk
- eTimerNote (16384): Display text as note instead of sending

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Unique timer identifier |
| `hour` | number | Hour component 0-23 |
| `minute` | number | Minute component 0-59 |
| `second` | number | Second component 0-59.999 |
| `text` | string | Text to send/display when timer fires |
| `flags` | number | Bitwise OR of flag constants |
| `scriptName` | string | Script function to call (optional) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eTimerAlreadyExists: Timer with this name exists
  - eTimeInvalid: Invalid time values

## Example

```lua
-- Timer that fires every 30 seconds
AddTimer("keepalive", 0, 0, 30, "look", eTimerEnabled, "")

```

```lua
-- Timer that fires at 6:00 PM daily with script callback
AddTimer("daily", 18, 0, 0, "", eTimerEnabled + eTimerAtTime, "OnDailyReset")

```

## See Also

[[DeleteTimer|Lua-API-0.0.0-dev-DeleteTimer]], [[EnableTimer|Lua-API-0.0.0-dev-EnableTimer]], [[GetTimer|Lua-API-0.0.0-dev-GetTimer]], [[DoAfter|Lua-API-0.0.0-dev-DoAfter]]

---

*Source: `world_timers.cpp` line 138*