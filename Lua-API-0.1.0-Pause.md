# Pause

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.Pause(flag)
```

Pauses or resumes output display (freeze mode).
When paused, new MUD output is buffered but not displayed.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `flag` | boolean, optional | true to pause, false to resume. Default: true |

## Example

```lua
-- Pause during intense spam
Pause(true)
DoAfterSpecial(5, "Pause(false)", sendto.script)  -- Resume in 5 seconds

-- Toggle pause
local paused = GetOption("freeze") == 1
Pause(not paused)

```

## See Also

[[Redraw|Lua-API-0.1.0-Redraw]]

---

*Source: `world_utilities.cpp` line 3520*