# DatabaseList

**Category:** [[Database Functions|Lua-API-0.1.0-Database]]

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

[[DatabaseOpen|Lua-API-0.1.0-DatabaseOpen]], [[DatabaseClose|Lua-API-0.1.0-DatabaseClose]], [[DatabaseInfo|Lua-API-0.1.0-DatabaseInfo]]

---

*Source: `world_database.cpp` line 1031*