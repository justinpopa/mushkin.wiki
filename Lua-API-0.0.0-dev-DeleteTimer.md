# DeleteTimer

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

```lua
world.DeleteTimer(name)
```

Permanently removes a timer from the world. The timer will no longer fire.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the timer to delete |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eTimerNotFound: No timer with this name exists

## Example

```lua
DeleteTimer("keepalive")

```

## See Also

[[AddTimer|Lua-API-0.0.0-dev-AddTimer]], [[DeleteTimerGroup|Lua-API-0.0.0-dev-DeleteTimerGroup]], [[DeleteTemporaryTimers|Lua-API-0.0.0-dev-DeleteTemporaryTimers]], [[IsTimer|Lua-API-0.0.0-dev-IsTimer]]

---

*Source: `world_timers.cpp` line 327*