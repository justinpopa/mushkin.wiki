# EnableTimerGroup

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

```lua
world.EnableTimerGroup(groupName, enabled)
```

Enables or disables all timers that belong to a named group.
Groups provide a way to organize related timers and control them together.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `groupName` | string | Name of the timer group |
| `enabled` | boolean | True to enable all, false to disable all |

## Returns

**number**: Count of timers affected

## Example

```lua
-- Disable all combat timers
local count = EnableTimerGroup("combat", false)
Note("Disabled " .. count .. " combat timers")

```

## See Also

[[EnableTimer|Lua-API-0.0.0-dev-EnableTimer]], [[DeleteTimerGroup|Lua-API-0.0.0-dev-DeleteTimerGroup]], [[SetTimerOption|Lua-API-0.0.0-dev-SetTimerOption]]

---

*Source: `world_timers.cpp` line 967*