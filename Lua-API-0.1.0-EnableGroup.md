# EnableGroup

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.EnableGroup(group_name, enabled)
```

Enables or disables all triggers, aliases, and timers in a named group.
Groups provide a convenient way to organize related automation items.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `group_name` | string | Name of the group (case-sensitive) |
| `enabled` | boolean, optional | true to enable, false to disable. Default: true |

## Returns

**number**: Total count of items affected (triggers + aliases + timers)

## Example

```lua
-- Disable combat automation when out of combat
function OnCombatEnd()
    local count = EnableGroup("combat", false)
    Note("Disabled " .. count .. " combat items")
end

-- Re-enable when combat starts
function OnCombatStart()
    EnableGroup("combat", true)
end

-- Toggle a group
local enabled = GetVariable("social_enabled") == "1"
EnableGroup("social_triggers", not enabled)
SetVariable("social_enabled", enabled and "0" or "1")

```

## See Also

[[DeleteGroup|Lua-API-0.1.0-DeleteGroup]], [[EnableTriggerGroup|Lua-API-0.1.0-EnableTriggerGroup]], [[EnableAliasGroup|Lua-API-0.1.0-EnableAliasGroup]], [[EnableTimerGroup|Lua-API-0.1.0-EnableTimerGroup]]

---

*Source: `world_utilities.cpp` line 1606*