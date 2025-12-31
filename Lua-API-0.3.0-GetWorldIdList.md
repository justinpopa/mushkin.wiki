# GetWorldIdList

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.GetWorldIdList()
```

Returns a table of all open world IDs.
Note: In the Qt version, returns only the current world ID.

## Returns

**table**: Array of world ID strings (1-indexed)

## Example

```lua
local ids = GetWorldIdList()
for i, id in ipairs(ids) do
    Note("World ID " .. i .. ": " .. id)
end

```

## See Also

[[GetWorldList|Lua-API-0.3.0-GetWorldList]], [[GetWorldID|Lua-API-0.3.0-GetWorldID]]

---

*Source: `world_utilities.cpp` line 2883*