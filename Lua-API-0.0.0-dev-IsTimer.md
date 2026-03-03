# IsTimer

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

```lua
world.IsTimer(name)
```

Checks whether a timer with the given name exists in the current world.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the timer to check |

## Returns

**number**: Error code:
  - eOK (0): Timer exists
  - eTimerNotFound: No timer with this name

## Example

```lua
if IsTimer("keepalive") == eOK then
    Note("Keepalive timer exists")
end

```

## See Also

[[AddTimer|Lua-API-0.0.0-dev-AddTimer]], [[GetTimer|Lua-API-0.0.0-dev-GetTimer]], [[GetTimerList|Lua-API-0.0.0-dev-GetTimerList]]

---

*Source: `world_timers.cpp` line 413*