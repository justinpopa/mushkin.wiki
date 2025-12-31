# TraceOut

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.TraceOut(message)
```

Outputs a message to the trace output (if tracing is enabled).
The message is routed through the ON_PLUGIN_TRACE callback,
allowing plugins to intercept and handle trace output.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `message` | string | Message to output to trace |

## Example

```lua
-- Debug output only shown when tracing
TraceOut("Processing line: " .. line)
TraceOut("Match found at position " .. pos)

-- Conditional debug info
if debugging then
    SetTrace(true)
    TraceOut("Entering combat mode")
end

```

## See Also

[[Trace|Lua-API-0.3.0-Trace]], [[SetTrace|Lua-API-0.3.0-SetTrace]], [[GetTrace|Lua-API-0.3.0-GetTrace]]

---

*Source: `world_utilities.cpp` line 2470*