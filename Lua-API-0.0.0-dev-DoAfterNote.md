# DoAfterNote

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

```lua
world.DoAfterNote(seconds, text)
```

Creates a temporary one-shot timer that displays a note after a delay.
Equivalent to DoAfterSpecial(seconds, text, 2).

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `seconds` | number | Delay in seconds before displaying |
| `text` | string | Text to display as note |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eTimeInvalid: Seconds <= 0

## Example

```lua
-- Remind player after 60 seconds
DoAfterNote(60, "Don't forget to save!")

```

## See Also

[[DoAfter|Lua-API-0.0.0-dev-DoAfter]], [[DoAfterSpecial|Lua-API-0.0.0-dev-DoAfterSpecial]], [[DoAfterSpeedWalk|Lua-API-0.0.0-dev-DoAfterSpeedWalk]]

---

*Source: `world_timers.cpp` line 859*