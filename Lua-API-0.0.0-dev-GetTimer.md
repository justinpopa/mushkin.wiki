# GetTimer

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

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

[[AddTimer|Lua-API-0.0.0-dev-AddTimer]], [[GetTimerInfo|Lua-API-0.0.0-dev-GetTimerInfo]], [[GetTimerOption|Lua-API-0.0.0-dev-GetTimerOption]], [[IsTimer|Lua-API-0.0.0-dev-IsTimer]]

---

*Source: `world_timers.cpp` line 457*