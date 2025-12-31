# GetWorldList

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.GetWorldList()
```

Returns a table of all open world names.
Note: In the Qt version, returns only the current world name.

## Returns

**table**: Array of world names (1-indexed)

## Example

```lua
local worlds = GetWorldList()
for i, name in ipairs(worlds) do
    Note("World " .. i .. ": " .. name)
end

```

## See Also

[[GetWorldIdList|Lua-API-0.3.0-GetWorldIdList]], [[GetWorldID|Lua-API-0.3.0-GetWorldID]]

---

*Source: `world_utilities.cpp` line 2852*