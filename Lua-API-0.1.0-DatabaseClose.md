# DatabaseClose

**Category:** [[Database Functions|Lua-API-0.1.0-Database]]

```lua
world.DatabaseClose(Name)
```

Closes a database connection and releases all resources.
Automatically finalizes any outstanding prepared statement.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name from DatabaseOpen |

## Returns

**number**: Error code:
  - SQLITE_OK (0): Success
  - DATABASE_ERROR_ID_NOT_FOUND (-1): Database name not found
  - DATABASE_ERROR_NOT_OPEN (-2): Database not open

## Example

```lua
DatabaseClose("mydb")

```

## See Also

[[DatabaseOpen|Lua-API-0.1.0-DatabaseOpen]], [[DatabaseList|Lua-API-0.1.0-DatabaseList]]

---

*Source: `world_database.cpp` line 78*