# SetTrace

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.SetTrace(enable)
```

Enables or disables trace mode.
Outputs "TRACE: Trace on" or "TRACE: Trace off" message when state changes.

When trace is enabled, detailed script execution information is logged.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `enable` | boolean | true to enable tracing, false to disable |

## Example

```lua
-- Enable tracing for debugging
SetTrace(true)
-- ... run problematic code ...
SetTrace(false)

-- Toggle trace mode
SetTrace(not Trace())

```

## See Also

[[Trace|Lua-API-0.3.0-Trace]], [[GetTrace|Lua-API-0.3.0-GetTrace]], [[TraceOut|Lua-API-0.3.0-TraceOut]]

---

*Source: `world_utilities.cpp` line 2539*