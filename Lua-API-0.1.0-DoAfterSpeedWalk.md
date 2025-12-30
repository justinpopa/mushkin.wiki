# DoAfterSpeedWalk

**Category:** [[Timer Functions|Lua-API-0.1.0-Timers]]

```lua
world.DoAfterSpeedWalk(seconds, text)
```

Creates a temporary one-shot timer that executes a speedwalk after a delay.
Equivalent to DoAfterSpecial(seconds, text, 11).

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `seconds` | number | Delay in seconds before speedwalking |
| `text` | string | Speedwalk string (e.g., "3n2e4s") |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eTimeInvalid: Seconds <= 0

## Example

```lua
-- Start speedwalk after 2 seconds
DoAfterSpeedWalk(2, "5n3w2s")

```

## See Also

[[DoAfter|Lua-API-0.1.0-DoAfter]], [[DoAfterNote|Lua-API-0.1.0-DoAfterNote]], [[DoAfterSpecial|Lua-API-0.1.0-DoAfterSpecial]], `SpeedWalk`

---

*Source: `world_timers.cpp` line 958*