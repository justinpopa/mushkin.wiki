# Trace

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.Trace()
```

Returns the current trace setting.
Trace mode outputs detailed information about script execution.

## Returns

**boolean**: true if tracing is enabled, false otherwise

## Example

```lua
if Trace() then
    Note("Tracing is currently enabled")
end

```

## See Also

[[SetTrace|Lua-API-0.1.0-SetTrace]], [[GetTrace|Lua-API-0.1.0-GetTrace]], [[TraceOut|Lua-API-0.1.0-TraceOut]]

---

*Source: `world_utilities.cpp` line 2446*