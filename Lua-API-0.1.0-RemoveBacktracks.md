# RemoveBacktracks

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.RemoveBacktracks(speedwalk)
```

Removes redundant back-and-forth movements from a speedwalk string.
Opposite directions that cancel each other out are removed.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `speedwalk` | string | Speedwalk notation string |

## Returns

**string**: Optimized speedwalk string, or error starting with "*"

## Example

```lua
local optimized = RemoveBacktracks("nsew")
-- Returns: "" (north-south and east-west cancel out)

local optimized = RemoveBacktracks("3n2sne")
-- Returns: "nne" (3n-2s = 1n, plus ne)

-- Optimize recorded paths
local path = recorded_movements
path = RemoveBacktracks(path)
Note("Optimized path: " .. path)

```

## See Also

[[EvaluateSpeedwalk|Lua-API-0.1.0-EvaluateSpeedwalk]], [[ReverseSpeedwalk|Lua-API-0.1.0-ReverseSpeedwalk]], `Speedwalk`

---

*Source: `world_utilities.cpp` line 2745*