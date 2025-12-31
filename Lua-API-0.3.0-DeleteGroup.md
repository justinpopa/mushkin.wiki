# DeleteGroup

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.DeleteGroup(group_name)
```

Deletes all triggers, aliases, and timers in a named group.
This permanently removes all items in the group - use with caution.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `group_name` | string | Name of the group to delete (case-sensitive) |

## Returns

**number**: Total count of items deleted (triggers + aliases + timers)

## Example

```lua
-- Clean up temporary automation
local count = DeleteGroup("temp_quest")
Note("Cleaned up " .. count .. " quest items")

-- Uninstall a feature
function UninstallCombatModule()
    DeleteGroup("combat_triggers")
    DeleteGroup("combat_aliases")
    DeleteGroup("combat_timers")
    Note("Combat module removed")
end

```

## See Also

[[EnableGroup|Lua-API-0.3.0-EnableGroup]], [[DeleteTrigger|Lua-API-0.3.0-DeleteTrigger]], [[DeleteAlias|Lua-API-0.3.0-DeleteAlias]], [[DeleteTimer|Lua-API-0.3.0-DeleteTimer]]

---

*Source: `world_utilities.cpp` line 1684*