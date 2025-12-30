# GetUniqueNumber

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.GetUniqueNumber()
```

Returns a unique number based on timestamp and counter.
Useful for generating unique identifiers.

## Returns

**number**: Unique number that increases with each call

## Example

```lua
local id = GetUniqueNumber()
local timerName = "timer_" .. id

```

## See Also

[[GetUniqueID|Lua-API-0.1.0-GetUniqueID]], [[CreateGUID|Lua-API-0.1.0-CreateGUID]]

---

*Source: `world_utilities.cpp` line 263*