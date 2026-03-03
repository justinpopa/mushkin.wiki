# IsTrigger

**Category:** [[Trigger Functions|Lua-API-0.0.0-dev-Triggers]]

```lua
world.IsTrigger(name)
```

Checks whether a trigger with the given name exists in the current world.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the trigger to check |

## Returns

**number**: Error code:
  - eOK (0): Trigger exists
  - eTriggerNotFound: No trigger with this name

## Example

```lua
if IsTrigger("combat") == eOK then
    Note("Combat trigger is defined")
else
    Note("Combat trigger not found")
end

```

## See Also

[[AddTrigger|Lua-API-0.0.0-dev-AddTrigger]], [[GetTrigger|Lua-API-0.0.0-dev-GetTrigger]], [[GetTriggerList|Lua-API-0.0.0-dev-GetTriggerList]]

---

*Source: `world_triggers.cpp` line 377*