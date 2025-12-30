# TranslateDebug

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.TranslateDebug(message)
```

Calls a Debug function in a translator Lua script (if loaded).
Note: This feature is not implemented in the Qt version.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `message` | string | Debug message to pass to translator |

## Returns

**number**: Status code:
  - 1: No translator script loaded (always returns this in Qt version)

## See Also

[[Trace|Lua-API-0.1.0-Trace]], [[TraceOut|Lua-API-0.1.0-TraceOut]]

---

*Source: `world_utilities.cpp` line 973*