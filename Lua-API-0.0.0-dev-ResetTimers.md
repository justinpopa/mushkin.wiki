# ResetTimers

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

```lua
world.ResetTimers()
```

Resets all timers in the current world to fire again from the current time.
Useful after reconnecting or resuming a session.

## Returns

**none**: No return value

## Example

```lua
-- Reset all timers on connect
function OnConnect()
    ResetTimers()
end

```

## See Also

[[ResetTimer|Lua-API-0.0.0-dev-ResetTimer]], [[AddTimer|Lua-API-0.0.0-dev-AddTimer]], [[EnableTimerGroup|Lua-API-0.0.0-dev-EnableTimerGroup]]

---

*Source: `world_timers.cpp` line 676*