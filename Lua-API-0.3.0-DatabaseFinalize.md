# DatabaseFinalize

**Category:** [[Database Functions|Lua-API-0.3.0-Database]]

```lua
world.DatabaseFinalize(Name)
```

Finalizes (discards) a prepared statement and frees its resources.
Must be called after using DatabasePrepare before preparing another statement.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |

## Returns

**number**: Error code:
  - SQLITE_OK (0): Success
  - DATABASE_ERROR_ID_NOT_FOUND (-1): Database not found
  - DATABASE_ERROR_NO_PREPARED_STATEMENT (-4): No statement to finalize

## Example

```lua
DatabasePrepare("mydb", "SELECT * FROM items")
-- ... process rows ...
DatabaseFinalize("mydb")  -- Free resources

```

## See Also

[[DatabasePrepare|Lua-API-0.3.0-DatabasePrepare]], [[DatabaseStep|Lua-API-0.3.0-DatabaseStep]], [[DatabaseReset|Lua-API-0.3.0-DatabaseReset]]

---

*Source: `world_database.cpp` line 247*