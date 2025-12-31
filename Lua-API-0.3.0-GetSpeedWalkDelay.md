# GetSpeedWalkDelay

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.GetSpeedWalkDelay()
```

Returns the speedwalk delay in milliseconds.
This is the delay between sending each command during speedwalk.

## Returns

**number**: Delay in milliseconds between speedwalk commands

## Example

```lua
local delay = GetSpeedWalkDelay()
Note("Speedwalk delay: " .. delay .. "ms")

```

## See Also

[[SetSpeedWalkDelay|Lua-API-0.3.0-SetSpeedWalkDelay]], `Speedwalk`

---

*Source: `world_utilities.cpp` line 2627*