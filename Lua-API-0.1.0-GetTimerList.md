# GetTimerList

**Category:** [[Timer Functions|Lua-API-0.1.0-Timers]]

```lua
world.GetTimerList()
```

Returns an array of all timer names defined in the current world.
Useful for iterating over all timers or checking what timers exist.

## Returns

**table**: Array of timer name strings, or empty table if no timers

## Example

```lua
local timers = GetTimerList()
Note("Found " .. #timers .. " timers:")
for i, name in ipairs(timers) do
    Note("  " .. name)
end

```

## See Also

[[GetTimer|Lua-API-0.1.0-GetTimer]], [[GetTimerInfo|Lua-API-0.1.0-GetTimerInfo]], [[IsTimer|Lua-API-0.1.0-IsTimer]], [[GetPluginTimerList|Lua-API-0.1.0-GetPluginTimerList]]

---

*Source: `world_timers.cpp` line 645*