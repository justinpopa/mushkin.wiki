# DatabaseStep

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

```lua
world.DatabaseStep(Name)
```

Executes the next step of a prepared statement. For SELECT queries,
call repeatedly until SQLITE_DONE to iterate through all rows.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |

## Returns

**number**: Result code:
  - SQLITE_ROW (100): Row is available, use DatabaseColumnValue to read it
  - SQLITE_DONE (101): No more rows / statement complete
  - DatabaseError::IdNotFound (-1): Database not found
  - DatabaseError::NoPreparedStatement (-4): No statement prepared

## Example

```lua
DatabasePrepare("mydb", "SELECT name, level FROM players")
while DatabaseStep("mydb") == 100 do  -- SQLITE_ROW
    local name = DatabaseColumnValue("mydb", 1)
    local level = DatabaseColumnValue("mydb", 2)
    Note(name .. " is level " .. level)
end
DatabaseFinalize("mydb")

```

## See Also

[[DatabasePrepare|Lua-API-0.0.0-dev-DatabasePrepare]], [[DatabaseColumnValue|Lua-API-0.0.0-dev-DatabaseColumnValue]], [[DatabaseFinalize|Lua-API-0.0.0-dev-DatabaseFinalize]]

---

*Source: `world_database.cpp` line 203*