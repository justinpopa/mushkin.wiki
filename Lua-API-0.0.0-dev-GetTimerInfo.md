# GetTimerInfo

**Category:** [[Timer Functions|Lua-API-0.0.0-dev-Timers]]

```lua
world.GetTimerInfo(name, info_type)
```

Gets specific information about a timer using numeric info type codes.
MUSHclient-compatible function for querying individual timer properties.

Info types:
- 1: Hour (number) - at-time or interval hour
- 2: Minute (number)
- 3: Second (number)
- 4: Contents/send text (string)
- 5: Script procedure name (string)
- 6: Omit from log (boolean)
- 7: Enabled (boolean)
- 8: Is at-time timer (boolean)
- 9: One-shot (boolean)
- 10: Temporary (boolean)
- 11: Interval hour (number)
- 12: Interval minute (number)
- 13: Interval second (number)
- 14: Sequence/create order (number)
- 15: Group name (string)
- 16: Variable name (string)
- 17: User option (number)
- 18: Currently executing script (boolean)
- 19: Has script (boolean)
- 20: Invocation count (number)
- 21: Times matched (number)
- 22: When last fired (Unix timestamp)
- 23: Send-to destination (number)
- 24: Active when closed (boolean)
- 25: Seconds until next fire (number)
- 26: At-time formatted string (string)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the timer |
| `info_type` | number | Type of information to retrieve (1-26) |

## Returns

**varies**: Requested info, or nil if timer not found

## Example

```lua
-- Get seconds until timer fires
local secs = GetTimerInfo("keepalive", 25)
Note("Timer fires in " .. secs .. " seconds")

```

## See Also

[[GetTimer|Lua-API-0.0.0-dev-GetTimer]], [[GetTimerOption|Lua-API-0.0.0-dev-GetTimerOption]], [[SetTimerOption|Lua-API-0.0.0-dev-SetTimerOption]]

---

*Source: `world_timers.cpp` line 533*