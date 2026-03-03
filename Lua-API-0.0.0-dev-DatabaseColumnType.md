# DatabaseColumnType

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

```lua
world.DatabaseColumnType(Name, Column)
```

Returns the SQLite data type of a column value from the current row.
Column numbers are 1-based.

Type values:
- 1: SQLITE_INTEGER
- 2: SQLITE_FLOAT
- 3: SQLITE_TEXT
- 4: SQLITE_BLOB
- 5: SQLITE_NULL

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |
| `Column` | number | Column number (1-based) |

## Returns

**number**: Column type (1-5), or negative error code

## Example

```lua
local colType = DatabaseColumnType("mydb", 1)
if colType == 3 then  -- SQLITE_TEXT
    Note("Column 1 is text")
end

```

## See Also

[[DatabaseColumnValue|Lua-API-0.0.0-dev-DatabaseColumnValue]], [[DatabaseColumnName|Lua-API-0.0.0-dev-DatabaseColumnName]], [[DatabaseColumns|Lua-API-0.0.0-dev-DatabaseColumns]]

---

*Source: `world_database.cpp` line 419*