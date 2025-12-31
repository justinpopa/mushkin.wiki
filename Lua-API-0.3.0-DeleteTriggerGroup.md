# DeleteTriggerGroup

**Category:** [[Trigger Functions|Lua-API-0.3.0-Triggers]]

```lua
world.DeleteTriggerGroup(groupName)
```

Permanently deletes all triggers that belong to a named group.
Useful for cleaning up related triggers together.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `groupName` | string | Name of the trigger group |

## Returns

**number**: Count of triggers deleted

## Example

```lua
-- Remove all combat triggers
local count = DeleteTriggerGroup("combat")
Note("Deleted " .. count .. " combat triggers")

```

## See Also

[[DeleteTrigger|Lua-API-0.3.0-DeleteTrigger]], [[DeleteTemporaryTriggers|Lua-API-0.3.0-DeleteTemporaryTriggers]], [[EnableTriggerGroup|Lua-API-0.3.0-EnableTriggerGroup]]

---

*Source: `world_triggers.cpp` line 1495*