# EvaluateSpeedwalk

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.EvaluateSpeedwalk(speedwalk)
```

Parses speedwalk notation and expands it to individual movement commands.
Speedwalk notation uses shorthand for multiple directional commands.

Format: [count]direction repeated, e.g., "3n2e" means "n n n e e"

Direction codes: n(orth), s(outh), e(ast), w(est),
u(p), d(own), ne, nw, se, sw

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `speedwalk` | string | Speedwalk notation string |

## Returns

**string**: Newline-separated movement commands, or error starting with "*"

## Example

```lua
local expanded = EvaluateSpeedwalk("3n2e")
-- Returns: "north\nnorth\nnorth\neast\neast\n"

local path = EvaluateSpeedwalk("n3e2su")
-- Returns: "north\neast\neast\neast\nsouth\nsouth\nup\n"

-- Check for errors
local result = EvaluateSpeedwalk("3x")  -- Invalid direction
if result:sub(1,1) == "*" then
    Note("Error: " .. result)
end

```

## See Also

[[ReverseSpeedwalk|Lua-API-0.1.0-ReverseSpeedwalk]], [[RemoveBacktracks|Lua-API-0.1.0-RemoveBacktracks]], `Speedwalk`

---

*Source: `world_utilities.cpp` line 2677*