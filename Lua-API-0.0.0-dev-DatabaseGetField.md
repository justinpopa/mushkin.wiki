# DatabaseGetField

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

```lua
world.DatabaseGetField(Name, Sql)
```

Convenience function that executes SQL, returns the first column of the first row.
Automatically prepares, steps once, gets the value, and finalizes.
Ideal for simple queries like "SELECT count(*) FROM..." or "SELECT MAX(id) FROM...".

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |
| `Sql` | string | SQL query to execute |

## Returns

**varies**: First column value from first row, or nil if no results/error

## Example

```lua
local count = DatabaseGetField("mydb", "SELECT COUNT(*) FROM players")
Note("Total players: " .. (count or 0))

```

```lua
local name = DatabaseGetField("mydb", "SELECT name FROM players WHERE id = 1")

```

## See Also

[[DatabaseExec|Lua-API-0.0.0-dev-DatabaseExec]], [[DatabasePrepare|Lua-API-0.0.0-dev-DatabasePrepare]], [[DatabaseStep|Lua-API-0.0.0-dev-DatabaseStep]]

---

*Source: `world_database.cpp` line 869*