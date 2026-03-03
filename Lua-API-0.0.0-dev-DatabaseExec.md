# DatabaseExec

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

```lua
world.DatabaseExec(Name, Sql)
```

Executes an SQL statement directly without preparing it.
Ideal for statements that don't return rows (CREATE, INSERT, UPDATE, DELETE).
Cannot be used while a prepared statement is active.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |
| `Sql` | string | SQL statement to execute |

## Returns

**number**: Error code:
  - SQLITE_OK (0): Success
  - DatabaseError::IdNotFound (-1): Database not found
  - DatabaseError::HavePreparedStatement (-3): Must finalize first
  - Other SQLite error codes on SQL failure

## Example

```lua
-- Create a table
DatabaseExec("mydb", [[
    CREATE TABLE IF NOT EXISTS players (
        id INTEGER PRIMARY KEY,
        name TEXT,
        level INTEGER
    )
]])

```

```lua
-- Insert a record
DatabaseExec("mydb", "INSERT INTO players (name, level) VALUES ('Hero', 10)")

```

## See Also

[[DatabaseOpen|Lua-API-0.0.0-dev-DatabaseOpen]], [[DatabasePrepare|Lua-API-0.0.0-dev-DatabasePrepare]], [[DatabaseChanges|Lua-API-0.0.0-dev-DatabaseChanges]]

---

*Source: `world_database.cpp` line 312*