# DatabaseOpen

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

```lua
world.DatabaseOpen(Name, Filename, Flags)
```

Opens or creates a SQLite database for use by Lua scripts.
Each database is identified by a logical name used in subsequent calls.

SQLITE_OPEN_CREATE)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical name for this database connection |
| `Filename` | string | Path to database file, or ":memory:" for in-memory database |
| `Flags` | number | SQLite open flags (optional, default: SQLITE_OPEN_READWRITE \| |

## Returns

**number**: Error code:
  - SQLITE_OK (0): Success
  - DatabaseError::DatabaseAlreadyExists (-6): Name already used for different file
  - Other SQLite error codes on failure

## Example

```lua
-- Open a database file
local rc = DatabaseOpen("mydb", GetPluginInfo(GetPluginID(), 20) .. "data.db")
if rc ~= 0 then
    Note("Failed to open database: " .. DatabaseError("mydb"))
end

```

```lua
-- Create in-memory database
DatabaseOpen("temp", ":memory:")

```

## See Also

[[DatabaseClose|Lua-API-0.0.0-dev-DatabaseClose]], [[DatabaseExec|Lua-API-0.0.0-dev-DatabaseExec]], [[DatabaseError|Lua-API-0.0.0-dev-DatabaseError]]

---

*Source: `world_database.cpp` line 23*