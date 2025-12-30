# DatabaseColumnNames

**Category:** [[Database Functions|Lua-API-0.1.0-Database]]

```lua
world.DatabaseColumnNames(Name)
```

Returns a table containing all column names from the prepared statement.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |

## Returns

**table**: Array of column name strings (1-indexed), or empty table on error

## Example

```lua
local names = DatabaseColumnNames("mydb")
for i, name in ipairs(names) do
    Note("Column " .. i .. ": " .. name)
end

```

## See Also

[[DatabaseColumnName|Lua-API-0.1.0-DatabaseColumnName]], [[DatabaseColumns|Lua-API-0.1.0-DatabaseColumns]], [[DatabaseColumnValues|Lua-API-0.1.0-DatabaseColumnValues]]

---

*Source: `world_database.cpp` line 790*