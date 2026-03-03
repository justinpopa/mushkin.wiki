# EnableTrigger

**Category:** [[Trigger Functions|Lua-API-0.0.0-dev-Triggers]]

```lua
world.EnableTrigger(name, enabled)
```

Enables or disables a trigger without deleting it. Disabled triggers
remain in memory but won't match incoming text until re-enabled.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the trigger to enable/disable |
| `enabled` | boolean | True to enable, false to disable |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eTriggerNotFound: No trigger with this name exists

## Example

```lua
-- Disable combat triggers when not fighting
EnableTrigger("auto_attack", false)

```

```lua
-- Re-enable when combat starts
EnableTrigger("auto_attack", true)

```

## See Also

[[AddTrigger|Lua-API-0.0.0-dev-AddTrigger]], [[EnableTriggerGroup|Lua-API-0.0.0-dev-EnableTriggerGroup]], [[GetTriggerInfo|Lua-API-0.0.0-dev-GetTriggerInfo]]

---

*Source: `world_triggers.cpp` line 466*