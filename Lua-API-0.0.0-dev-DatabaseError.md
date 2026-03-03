# DatabaseError

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

```lua
world.DatabaseError(Name)
```

Returns the error message from the most recent SQLite operation.
Useful for diagnosing failed database operations.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |

## Returns

**string**: Error message, or empty string if no error

## Example

```lua
local rc = DatabaseExec("mydb", "INVALID SQL")
if rc ~= 0 then
    Note("SQL Error: " .. DatabaseError("mydb"))
end

```

## See Also

[[DatabaseOpen|Lua-API-0.0.0-dev-DatabaseOpen]], [[DatabaseExec|Lua-API-0.0.0-dev-DatabaseExec]], [[DatabasePrepare|Lua-API-0.0.0-dev-DatabasePrepare]]

---

*Source: `world_database.cpp` line 605*