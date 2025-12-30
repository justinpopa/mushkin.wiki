# MtSrand

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.MtSrand(seed)
```

Seeds the Mersenne Twister random number generator.
Useful for reproducible random sequences in testing or procedural content.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `seed` | number|table, optional | Seed value or table of seed values. If table, values are XOR'd together. Default: current time in milliseconds. |

## Example

```lua
-- Seed with specific value for reproducible results
MtSrand(12345)
local r1 = MtRand()  -- Always same value for seed 12345

-- Seed with current time (default behavior)
MtSrand()

-- Seed with multiple values
MtSrand({os.time(), GetUniqueNumber(), 42})

```

## See Also

[[MtRand|Lua-API-0.1.0-MtRand]]

---

*Source: `world_utilities.cpp` line 3251*