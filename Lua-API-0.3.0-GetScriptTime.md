# GetScriptTime

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.GetScriptTime()
```

Returns the total time spent executing scripts in seconds.
Useful for performance profiling and identifying slow scripts.

## Returns

**number**: Total script execution time in seconds (double precision)

## Example

```lua
local before = GetScriptTime()
-- Run expensive operation
expensiveFunction()
local after = GetScriptTime()
Note(string.format("Operation took %.3f seconds", after - before))

-- Monitor total script time
Note("Total script time: " .. GetScriptTime() .. " seconds")

```

## See Also

[[GetInfo|Lua-API-0.3.0-GetInfo]]

---

*Source: `world_utilities.cpp` line 3436*