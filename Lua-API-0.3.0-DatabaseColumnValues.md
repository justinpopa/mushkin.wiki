# DatabaseColumnValues

**Category:** [[Database Functions|Lua-API-0.3.0-Database]]

```lua
world.DatabaseColumnValues(Name)
```

Returns a table containing all column values from the current row.
Values are returned with appropriate Lua types.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |

## Returns

**table**: Array of column values (1-indexed), or empty table on error

## Example

```lua
while DatabaseStep("mydb") == 100 do
    local row = DatabaseColumnValues("mydb")
    Note("Row: " .. table.concat(row, ", "))
end

```

## See Also

[[DatabaseColumnValue|Lua-API-0.3.0-DatabaseColumnValue]], [[DatabaseColumnNames|Lua-API-0.3.0-DatabaseColumnNames]], [[DatabaseStep|Lua-API-0.3.0-DatabaseStep]]

---

*Source: `world_database.cpp` line 830*