# DeleteTimerGroup

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

```lua
world.DeleteTimerGroup(groupName)
```

Permanently deletes all timers that belong to a named group.
Useful for cleaning up related timers together.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `groupName` | string | Name of the timer group |

## Returns

**number**: Count of timers deleted

## Example

```lua
-- Remove all combat timers
local count = DeleteTimerGroup("combat")
Note("Deleted " .. count .. " combat timers")

```

## See Also

[[DeleteTimer|Lua-API-0.0.0-dev-DeleteTimer]], [[DeleteTemporaryTimers|Lua-API-0.0.0-dev-DeleteTemporaryTimers]], [[EnableTimerGroup|Lua-API-0.0.0-dev-EnableTimerGroup]]

---

*Source: `world_timers.cpp` line 1017*