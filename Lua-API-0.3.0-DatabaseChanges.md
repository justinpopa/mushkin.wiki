# DatabaseChanges

**Category:** [[Database Functions|Lua-API-0.3.0-Database]]

```lua
world.DatabaseChanges(Name)
```

Returns the number of rows modified by the most recent INSERT, UPDATE, or DELETE.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |

## Returns

**number**: Rows changed, or negative error code

## Example

```lua
DatabaseExec("mydb", "UPDATE players SET level = level + 1 WHERE active = 1")
local changed = DatabaseChanges("mydb")
Note("Updated " .. changed .. " players")

```

## See Also

[[DatabaseTotalChanges|Lua-API-0.3.0-DatabaseTotalChanges]], [[DatabaseExec|Lua-API-0.3.0-DatabaseExec]], [[DatabaseLastInsertRowid|Lua-API-0.3.0-DatabaseLastInsertRowid]]

---

*Source: `world_database.cpp` line 525*