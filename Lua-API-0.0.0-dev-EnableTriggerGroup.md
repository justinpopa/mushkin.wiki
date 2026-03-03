# EnableTriggerGroup

**Category:** [[Trigger Functions|Lua-API-0.0.0-dev-Triggers]]

```lua
world.EnableTriggerGroup(group_name, enabled)
```

Enables or disables all triggers that belong to a named group.
Groups provide a way to organize related triggers and control them together.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `group_name` | string | Name of the trigger group |
| `enabled` | boolean | True to enable all, false to disable all (optional, defaults to true) |

## Returns

**number**: Count of triggers affected

## Example

```lua
-- Disable all combat triggers
local count = EnableTriggerGroup("combat", false)
Note("Disabled " .. count .. " combat triggers")

```

```lua
-- Enable all triggers in the "healing" group
EnableTriggerGroup("healing", true)

```

## See Also

[[EnableTrigger|Lua-API-0.0.0-dev-EnableTrigger]], [[DeleteTriggerGroup|Lua-API-0.0.0-dev-DeleteTriggerGroup]], [[SetTriggerOption|Lua-API-0.0.0-dev-SetTriggerOption]]

---

*Source: `world_triggers.cpp` line 818*