# DatabaseColumnNames

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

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

[[DatabaseColumnName|Lua-API-0.0.0-dev-DatabaseColumnName]], [[DatabaseColumns|Lua-API-0.0.0-dev-DatabaseColumns]], [[DatabaseColumnValues|Lua-API-0.0.0-dev-DatabaseColumnValues]]

---

*Source: `world_database.cpp` line 791*