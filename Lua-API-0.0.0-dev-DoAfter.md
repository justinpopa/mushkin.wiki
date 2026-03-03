# DoAfter

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

```lua
world.DoAfter(seconds, text)
```

Creates a temporary one-shot timer that sends text to the MUD after a delay.
Simplest way to delay sending a command. Timer auto-deletes after firing.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `seconds` | number | Delay in seconds before sending |
| `text` | string | Text to send to MUD |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eTimeInvalid: Seconds <= 0

## Example

```lua
-- Send "look" after 5 seconds
DoAfter(5, "look")

```

```lua
-- Multiple delayed commands
DoAfter(1, "north")
DoAfter(2, "east")
DoAfter(3, "get sword")

```

## See Also

[[DoAfterSpecial|Lua-API-0.0.0-dev-DoAfterSpecial]], [[DoAfterNote|Lua-API-0.0.0-dev-DoAfterNote]], [[DoAfterSpeedWalk|Lua-API-0.0.0-dev-DoAfterSpeedWalk]], [[AddTimer|Lua-API-0.0.0-dev-AddTimer]]

---

*Source: `world_timers.cpp` line 712*