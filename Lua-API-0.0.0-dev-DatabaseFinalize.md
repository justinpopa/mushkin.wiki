# DatabaseFinalize

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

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
  - DatabaseError::IdNotFound (-1): Database not found
  - DatabaseError::NoPreparedStatement (-4): No statement to finalize

## Example

```lua
DatabasePrepare("mydb", "SELECT * FROM items")
-- ... process rows ...
DatabaseFinalize("mydb")  -- Free resources

```

## See Also

[[DatabasePrepare|Lua-API-0.0.0-dev-DatabasePrepare]], [[DatabaseStep|Lua-API-0.0.0-dev-DatabaseStep]], [[DatabaseReset|Lua-API-0.0.0-dev-DatabaseReset]]

---

*Source: `world_database.cpp` line 259*