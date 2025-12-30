# DeleteTemporaryTriggers

**Category:** [[Trigger Functions|Lua-API-0.1.0-Triggers]]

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

[[DeleteTrigger|Lua-API-0.1.0-DeleteTrigger]], [[DeleteTriggerGroup|Lua-API-0.1.0-DeleteTriggerGroup]], [[AddTrigger|Lua-API-0.1.0-AddTrigger]]

---

*Source: `world_triggers.cpp` line 1536*