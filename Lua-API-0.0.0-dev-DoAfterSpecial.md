# DoAfterSpecial

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

```lua
world.DoAfterSpecial(seconds, text, sendto)
```

Creates a temporary one-shot timer with a specified destination.
More flexible than DoAfter - can send to script, output, speedwalk, etc.

Send-to values:
- 0: World (send as command)
- 1: Command (queue command)
- 2: Output (display as note)
- 4: Status bar
- 5: Notepad (append)
- 6: Notepad (replace)
- 8: Variable
- 9: Execute (Lua)
- 10: Script (call function)
- 11: Speedwalk

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `seconds` | number | Delay in seconds (0.1 to 86399) |
| `text` | string | Text/code to execute |
| `sendto` | number | Destination (0-14) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eTimeInvalid: Seconds out of range
  - eBadParameter: Invalid sendto value

## Example

```lua
-- Execute Lua code after 5 seconds
DoAfterSpecial(5, "Note('Timer fired!')", 9)

```

```lua
-- Display note after 10 seconds
DoAfterSpecial(10, "Remember to check inventory!", 2)

```

## See Also

[[DoAfter|Lua-API-0.0.0-dev-DoAfter]], [[DoAfterNote|Lua-API-0.0.0-dev-DoAfterNote]], [[DoAfterSpeedWalk|Lua-API-0.0.0-dev-DoAfterSpeedWalk]], [[AddTimer|Lua-API-0.0.0-dev-AddTimer]]

---

*Source: `world_timers.cpp` line 771*