# GetReceivedBytes

**Category:** [[Information Functions|Lua-API-0.3.0-Info]]

```lua
world.GetReceivedBytes()
```

Gets the total number of bytes received from the MUD since connection.
Useful for monitoring network traffic or bandwidth usage.

## Returns

**number**: Total bytes received from MUD

## Example

```lua
local kb = GetReceivedBytes() / 1024
Note("Received " .. string.format("%.1f", kb) .. " KB from MUD")

```

## See Also

[[GetSentBytes|Lua-API-0.3.0-GetSentBytes]], [[GetLineCount|Lua-API-0.3.0-GetLineCount]], [[GetConnectDuration|Lua-API-0.3.0-GetConnectDuration]]

---

*Source: `world_info.cpp` line 59*