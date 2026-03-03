# DatabaseColumnName

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

```lua
world.DatabaseColumnName(Name, Column)
```

Returns the name of a column from the prepared statement.
Column numbers are 1-based.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |
| `Column` | number | Column number (1-based) |

## Returns

**string**: Column name, or empty string on error

## Example

```lua
DatabasePrepare("mydb", "SELECT name, level FROM players")
for i = 1, DatabaseColumns("mydb") do
    Note("Column " .. i .. ": " .. DatabaseColumnName("mydb", i))
end

```

## See Also

[[DatabaseColumnNames|Lua-API-0.0.0-dev-DatabaseColumnNames]], [[DatabaseColumns|Lua-API-0.0.0-dev-DatabaseColumns]], [[DatabaseColumnType|Lua-API-0.0.0-dev-DatabaseColumnType]]

---

*Source: `world_database.cpp` line 639*