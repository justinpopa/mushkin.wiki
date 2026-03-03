# DatabaseLastInsertRowid

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

```lua
world.DatabaseLastInsertRowid(Name)
```

Returns the rowid of the last successful INSERT operation.
Returned as a string to preserve precision for large rowids.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |

## Returns

**string**: Rowid as string, or empty string on error

## Example

```lua
DatabaseExec("mydb", "INSERT INTO players (name) VALUES ('NewPlayer')")
local id = DatabaseLastInsertRowid("mydb")
Note("Inserted player with ID: " .. id)

```

## See Also

[[DatabaseChanges|Lua-API-0.0.0-dev-DatabaseChanges]], [[DatabaseExec|Lua-API-0.0.0-dev-DatabaseExec]]

---

*Source: `world_database.cpp` line 993*