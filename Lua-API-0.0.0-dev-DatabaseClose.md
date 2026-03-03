# DatabaseClose

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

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
  - DatabaseError::IdNotFound (-1): Database name not found
  - DatabaseError::NotOpen (-2): Database not open

## Example

```lua
DatabaseClose("mydb")

```

## See Also

[[DatabaseOpen|Lua-API-0.0.0-dev-DatabaseOpen]], [[DatabaseList|Lua-API-0.0.0-dev-DatabaseList]]

---

*Source: `world_database.cpp` line 93*