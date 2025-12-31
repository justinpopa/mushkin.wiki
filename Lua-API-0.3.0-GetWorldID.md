# GetWorldID

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.GetWorldID()
```

Returns the unique identifier (GUID) for this world.
Each world has a unique ID that persists across sessions.

## Returns

**string**: World ID as a GUID string

## Example

```lua
local id = GetWorldID()
Note("World ID: " .. id)

-- Use for world-specific settings
SetVariable("world_" .. GetWorldID() .. "_setting", value)

```

## See Also

[[GetWorldList|Lua-API-0.3.0-GetWorldList]], [[GetWorldIdList|Lua-API-0.3.0-GetWorldIdList]]

---

*Source: `world_utilities.cpp` line 2827*