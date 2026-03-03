# DatabaseList

**Category:** [[Database Functions|Lua-API-0.0.0-dev-Database]]

```lua
world.DatabaseList()
```

Returns a table of all currently open database connection names.

## Returns

**table**: Array of database names (1-indexed)

## Example

```lua
local dbs = DatabaseList()
Note("Open databases: " .. #dbs)
for i, name in ipairs(dbs) do
    Note("  " .. name)
end

```

## See Also

[[DatabaseOpen|Lua-API-0.0.0-dev-DatabaseOpen]], [[DatabaseClose|Lua-API-0.0.0-dev-DatabaseClose]], [[DatabaseInfo|Lua-API-0.0.0-dev-DatabaseInfo]]

---

*Source: `world_database.cpp` line 1026*