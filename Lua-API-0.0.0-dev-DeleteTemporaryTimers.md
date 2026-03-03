# DeleteTemporaryTimers

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

```lua
world.DeleteTemporaryTimers()
```

Deletes all timers that were created with the eTimerTemporary flag.
Temporary timers are normally deleted when the world closes, but
this allows manual cleanup at any time.

## Returns

**number**: Count of timers deleted

## Example

```lua
-- Clean up temporary timers
local count = DeleteTemporaryTimers()
Note("Removed " .. count .. " temporary timers")

```

## See Also

[[DeleteTimer|Lua-API-0.0.0-dev-DeleteTimer]], [[DeleteTimerGroup|Lua-API-0.0.0-dev-DeleteTimerGroup]], [[AddTimer|Lua-API-0.0.0-dev-AddTimer]]

---

*Source: `world_timers.cpp` line 1073*