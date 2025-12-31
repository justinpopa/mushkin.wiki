# ResetTimer

**Category:** [[Timer Functions|Lua-API-0.3.0-Timers]]

```lua
world.ResetTimer(name)
```

Resets a timer to fire again from the current time. For interval timers,
this restarts the countdown. For at-time timers, recalculates next fire.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the timer to reset |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eTimerNotFound: No timer with this name exists

## Example

```lua
-- Reset timer when player does something
ResetTimer("idle_timeout")

```

## See Also

[[AddTimer|Lua-API-0.3.0-AddTimer]], [[EnableTimer|Lua-API-0.3.0-EnableTimer]], [[ResetTimers|Lua-API-0.3.0-ResetTimers]]

---

*Source: `world_timers.cpp` line 677*