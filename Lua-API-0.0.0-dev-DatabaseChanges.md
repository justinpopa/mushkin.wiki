# DatabaseChanges

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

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

[[DatabaseTotalChanges|Lua-API-0.0.0-dev-DatabaseTotalChanges]], [[DatabaseExec|Lua-API-0.0.0-dev-DatabaseExec]], [[DatabaseLastInsertRowid|Lua-API-0.0.0-dev-DatabaseLastInsertRowid]]

---

*Source: `world_database.cpp` line 532*