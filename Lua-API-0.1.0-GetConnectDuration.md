# GetConnectDuration

**Category:** [[Information Functions|Lua-API-0.1.0-Info]]

```lua
world.GetConnectDuration()
```

Gets the number of seconds since connecting to the MUD.
Returns 0 if not currently connected.

## Returns

**number**: Seconds connected, or 0 if not connected

## Example

```lua
local secs = GetConnectDuration()
local hours = math.floor(secs / 3600)
local mins = math.floor((secs % 3600) / 60)
Note("Connected for " .. hours .. " hours, " .. mins .. " minutes")

```

## See Also

[[IsConnected|Lua-API-0.1.0-IsConnected]], [[GetLineCount|Lua-API-0.1.0-GetLineCount]], [[GetReceivedBytes|Lua-API-0.1.0-GetReceivedBytes]]

---

*Source: `world_info.cpp` line 80*