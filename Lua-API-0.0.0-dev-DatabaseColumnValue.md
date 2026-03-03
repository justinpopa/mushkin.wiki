# DatabaseColumnValue

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

```lua
world.DatabaseColumnValue(Name, Column)
```

Returns the value of a column with appropriate Lua type from the current row.
Integer/float columns return numbers, text/blob return strings, NULL returns nil.
Column numbers are 1-based.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |
| `Column` | number | Column number (1-based) |

## Returns

**varies**: Column value with native Lua type, or nil on error/NULL

## Example

```lua
local name = DatabaseColumnValue("mydb", 1)   -- string
local level = DatabaseColumnValue("mydb", 2)  -- number

```

## See Also

[[DatabaseColumnText|Lua-API-0.0.0-dev-DatabaseColumnText]], [[DatabaseColumnValues|Lua-API-0.0.0-dev-DatabaseColumnValues]], [[DatabaseStep|Lua-API-0.0.0-dev-DatabaseStep]]

---

*Source: `world_database.cpp` line 755*