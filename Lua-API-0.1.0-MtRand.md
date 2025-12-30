# MtRand

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.MtRand()
```

Returns a random number from the Mersenne Twister RNG.
The Mersenne Twister provides high-quality random numbers with a very
long period (2^19937 - 1).

## Returns

**number**: Random double in range [0, 1)

## Example

```lua
-- Random float
local r = MtRand()  -- 0.0 to 0.999...

-- Random integer 1-100
local d100 = math.floor(MtRand() * 100) + 1

-- Random percentage check
if MtRand() < 0.25 then
    Note("25% chance occurred!")
end

```

## See Also

[[MtSrand|Lua-API-0.1.0-MtSrand]]

---

*Source: `world_utilities.cpp` line 3295*