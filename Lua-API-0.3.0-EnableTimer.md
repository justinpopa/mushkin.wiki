# EnableTimer

**Category:** [[Timer Functions|Lua-API-0.3.0-Timers]]

```lua
world.EnableTimer(name, enabled)
```

Enables or disables a timer without deleting it. Disabled timers
remain in memory but won't fire until re-enabled.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the timer to enable/disable |
| `enabled` | boolean | True to enable, false to disable |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eTimerNotFound: No timer with this name exists

## Example

```lua
-- Pause a timer temporarily
EnableTimer("keepalive", false)

```

## See Also

[[AddTimer|Lua-API-0.3.0-AddTimer]], [[EnableTimerGroup|Lua-API-0.3.0-EnableTimerGroup]], [[GetTimerInfo|Lua-API-0.3.0-GetTimerInfo]], [[ResetTimer|Lua-API-0.3.0-ResetTimer]]

---

*Source: `world_timers.cpp` line 257*