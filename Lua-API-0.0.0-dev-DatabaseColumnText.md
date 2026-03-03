# DatabaseColumnText

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

```lua
world.DatabaseColumnText(Name, Column)
```

Returns the value of a column as a string from the current row.
All value types are coerced to text representation.
Column numbers are 1-based.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |
| `Column` | number | Column number (1-based) |

## Returns

**string**: Column value as text, or nil on error

## Example

```lua
local name = DatabaseColumnText("mydb", 1)

```

## See Also

[[DatabaseColumnValue|Lua-API-0.0.0-dev-DatabaseColumnValue]], [[DatabaseColumnName|Lua-API-0.0.0-dev-DatabaseColumnName]], [[DatabaseStep|Lua-API-0.0.0-dev-DatabaseStep]]

---

*Source: `world_database.cpp` line 676*