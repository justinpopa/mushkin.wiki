# DeleteTimer

**Category:** [[Timer Functions|Lua-API-0.1.0-Timers]]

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

[[AddTimer|Lua-API-0.1.0-AddTimer]], [[DeleteTimerGroup|Lua-API-0.1.0-DeleteTimerGroup]], [[DeleteTemporaryTimers|Lua-API-0.1.0-DeleteTemporaryTimers]], [[IsTimer|Lua-API-0.1.0-IsTimer]]

---

*Source: `world_timers.cpp` line 216*