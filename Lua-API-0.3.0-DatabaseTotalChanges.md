# DatabaseTotalChanges

**Category:** [[Database Functions|Lua-API-0.3.0-Database]]

```lua
world.DatabaseTotalChanges(Name)
```

Returns the total number of rows modified since the database connection was opened.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `Name` | string | Logical database name |

## Returns

**number**: Total rows changed, or negative error code

## Example

```lua
local total = DatabaseTotalChanges("mydb")
Note("Total changes this session: " .. total)

```

## See Also

[[DatabaseChanges|Lua-API-0.3.0-DatabaseChanges]], [[DatabaseOpen|Lua-API-0.3.0-DatabaseOpen]]

---

*Source: `world_database.cpp` line 563*