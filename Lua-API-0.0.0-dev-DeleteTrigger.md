# DeleteTrigger

**Category:** [[Trigger Functions|Lua-API-0.0.0-dev-Triggers]]

```lua
world.DeleteTrigger(name)
```

Permanently removes a trigger from the world. The trigger will no longer
match incoming text after deletion.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the trigger to delete |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eTriggerNotFound: No trigger with this name exists

## Example

```lua
-- Remove a trigger when no longer needed
DeleteTrigger("low_health")

```

## See Also

[[AddTrigger|Lua-API-0.0.0-dev-AddTrigger]], [[DeleteTriggerGroup|Lua-API-0.0.0-dev-DeleteTriggerGroup]], [[DeleteTemporaryTriggers|Lua-API-0.0.0-dev-DeleteTemporaryTriggers]], [[IsTrigger|Lua-API-0.0.0-dev-IsTrigger]]

---

*Source: `world_triggers.cpp` line 336*