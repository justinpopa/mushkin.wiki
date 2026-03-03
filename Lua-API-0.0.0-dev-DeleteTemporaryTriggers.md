# DeleteTemporaryTriggers

**Category:** [[Trigger Functions|Lua-API-0.0.0-dev-Triggers]]

```lua
world.DeleteTemporaryTriggers()
```

Deletes all triggers that were created with the eTemporary flag.
Temporary triggers are normally deleted when the world closes, but
this allows manual cleanup at any time.

## Returns

**number**: Count of triggers deleted

## Example

```lua
-- Clean up temporary triggers
local count = DeleteTemporaryTriggers()
Note("Removed " .. count .. " temporary triggers")

```

## See Also

[[DeleteTrigger|Lua-API-0.0.0-dev-DeleteTrigger]], [[DeleteTriggerGroup|Lua-API-0.0.0-dev-DeleteTriggerGroup]], [[AddTrigger|Lua-API-0.0.0-dev-AddTrigger]]

---

*Source: `world_triggers.cpp` line 1351*