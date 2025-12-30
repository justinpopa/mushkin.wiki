# GetTimer

**Category:** [[Timer Functions|Lua-API-0.1.0-Timers]]

```lua
world.GetTimer(name)
```

Retrieves complete details about a timer including its timing,
response text, flags, and script. Returns multiple values.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the timer to retrieve |

## Returns

**number, number, number, number, string, number, string**: Multiple values:
  1. Error code (eOK on success, eTimerNotFound if not found)
  2. Hour component
  3. Minute component
  4. Second component (as float)
  5. Response text
  6. Flags (bitwise OR of timer flags)
  7. Script function name

## Example

```lua
local code, hour, minute, second, text, flags, script = GetTimer("keepalive")
if code == eOK then
    Note("Timer fires every " .. hour .. ":" .. minute .. ":" .. second)
end

```

## See Also

[[AddTimer|Lua-API-0.1.0-AddTimer]], [[GetTimerInfo|Lua-API-0.1.0-GetTimerInfo]], [[GetTimerOption|Lua-API-0.1.0-GetTimerOption]], [[IsTimer|Lua-API-0.1.0-IsTimer]]

---

*Source: `world_timers.cpp` line 350*