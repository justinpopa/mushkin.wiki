# SetSpeedWalkDelay

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.SetSpeedWalkDelay(delay)
```

Sets the speedwalk delay in milliseconds.
Lower values make speedwalk faster, higher values add more delay.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `delay` | number | Delay in milliseconds between speedwalk commands |

## Example

```lua
-- Fast speedwalk
SetSpeedWalkDelay(100)

-- Slow, cautious speedwalk
SetSpeedWalkDelay(1000)

-- Adjust based on lag
if GetInfo(248) > 500 then  -- If lag is high
    SetSpeedWalkDelay(2000)
end

```

## See Also

[[GetSpeedWalkDelay|Lua-API-0.1.0-GetSpeedWalkDelay]], `Speedwalk`

---

*Source: `world_utilities.cpp` line 2646*