# ReverseSpeedwalk

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.ReverseSpeedwalk(speedwalk)
```

Reverses a speedwalk string to create the return path.
Each direction is reversed (n→s, e→w, u→d, etc.) and the order is flipped.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `speedwalk` | string | Speedwalk notation string |

## Returns

**string**: Reversed speedwalk string, or error starting with "*"

## Example

```lua
local back = ReverseSpeedwalk("3n2e")
-- Returns: "2w3s" (2 west, 3 south)

-- Store path and return path
local path_to = "3neu"
local path_back = ReverseSpeedwalk(path_to)  -- "dsw3"

```

## See Also

[[EvaluateSpeedwalk|Lua-API-0.3.0-EvaluateSpeedwalk]], [[RemoveBacktracks|Lua-API-0.3.0-RemoveBacktracks]], `Speedwalk`

---

*Source: `world_utilities.cpp` line 2718*