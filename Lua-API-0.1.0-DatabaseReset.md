# DatabaseReset

**Category:** [[Database Functions|Lua-API-0.1.0-Database]]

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
  - DATABASE_ERROR_NO_PREPARED_STATEMENT (-4): No statement to reset

## Example

```lua
-- Re-run a query after modifying parameters
DatabaseReset("mydb")
while DatabaseStep("mydb") == 100 do
    -- Process rows again
end

```

## See Also

[[DatabasePrepare|Lua-API-0.1.0-DatabasePrepare]], [[DatabaseStep|Lua-API-0.1.0-DatabaseStep]], [[DatabaseFinalize|Lua-API-0.1.0-DatabaseFinalize]]

---

*Source: `world_database.cpp` line 475*