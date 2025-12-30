# DatabasePrepare

**Category:** [[Database Functions|Lua-API-0.1.0-Database]]

```lua
world.DatabasePrepare(Name, Sql)
```

Prepares (compiles) an SQL statement for execution with parameters.
Only one prepared statement is allowed per database at a time.
Must be finalized with DatabaseFinalize before preparing another.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |
| `Sql` | string | SQL statement to prepare (can include ? placeholders) |

## Returns

**number**: Error code:
  - SQLITE_OK (0): Success
  - DATABASE_ERROR_ID_NOT_FOUND (-1): Database name not found
  - DATABASE_ERROR_NOT_OPEN (-2): Database not open
  - DATABASE_ERROR_HAVE_PREPARED_STATEMENT (-3): Statement already prepared

## Example

```lua
DatabasePrepare("mydb", "SELECT * FROM players WHERE name = ?")
-- Bind parameters and execute with DatabaseStep

```

## See Also

[[DatabaseStep|Lua-API-0.1.0-DatabaseStep]], [[DatabaseFinalize|Lua-API-0.1.0-DatabaseFinalize]], [[DatabaseExec|Lua-API-0.1.0-DatabaseExec]]

---

*Source: `world_database.cpp` line 128*