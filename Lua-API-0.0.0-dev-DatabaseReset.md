# DatabaseReset

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

```lua
world.DatabaseReset(Name)
```

Resets a prepared statement to the beginning, allowing re-execution.
Useful for re-executing the same query with different bound parameters.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |

## Returns

**number**: Error code:
  - SQLITE_OK (0): Success
  - DatabaseError::NoPreparedStatement (-4): No statement to reset

## Example

```lua
-- Re-run a query after modifying parameters
DatabaseReset("mydb")
while DatabaseStep("mydb") == 100 do
    -- Process rows again
end

```

## See Also

[[DatabasePrepare|Lua-API-0.0.0-dev-DatabasePrepare]], [[DatabaseStep|Lua-API-0.0.0-dev-DatabaseStep]], [[DatabaseFinalize|Lua-API-0.0.0-dev-DatabaseFinalize]]

---

*Source: `world_database.cpp` line 483*