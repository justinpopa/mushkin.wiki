# DatabaseInfo

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

```lua
world.DatabaseInfo(Name, InfoType)
```

Returns information about a database connection.

Info types:
- 1: Disk filename (string)
- 2: Has prepared statement (boolean)
- 3: Has valid row after DatabaseStep (boolean)
- 4: Number of columns in prepared statement (number)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |
| `InfoType` | number | Type of information (1-4) |

## Returns

**varies**: Requested info, or nil if database not found

## Example

```lua
local filename = DatabaseInfo("mydb", 1)
Note("Database file: " .. filename)

```

## See Also

[[DatabaseOpen|Lua-API-0.0.0-dev-DatabaseOpen]], [[DatabaseList|Lua-API-0.0.0-dev-DatabaseList]], [[DatabaseColumns|Lua-API-0.0.0-dev-DatabaseColumns]]

---

*Source: `world_database.cpp` line 936*