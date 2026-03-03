# DatabaseColumns

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

```lua
world.DatabaseColumns(Name)
```

Returns the number of columns in the result set of a prepared statement.
Can be called immediately after DatabasePrepare.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |

## Returns

**number**: Column count, or negative error code

## Example

```lua
DatabasePrepare("mydb", "SELECT name, level, gold FROM players")
local cols = DatabaseColumns("mydb")  -- Returns 3

```

## See Also

[[DatabaseColumnName|Lua-API-0.0.0-dev-DatabaseColumnName]], [[DatabaseColumnType|Lua-API-0.0.0-dev-DatabaseColumnType]], [[DatabaseColumnValue|Lua-API-0.0.0-dev-DatabaseColumnValue]]

---

*Source: `world_database.cpp` line 377*