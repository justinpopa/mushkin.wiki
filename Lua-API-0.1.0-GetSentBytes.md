# GetSentBytes

**Category:** [[Information Functions|Lua-API-0.1.0-Info]]

```lua
world.GetSentBytes()
```

Gets the total number of bytes sent to the MUD since connection.
Useful for monitoring network traffic or implementing quotas.

## Returns

**number**: Total bytes sent to MUD

## Example

```lua
local kb = GetSentBytes() / 1024
Note("Sent " .. string.format("%.1f", kb) .. " KB to MUD")

```

## See Also

[[GetReceivedBytes|Lua-API-0.1.0-GetReceivedBytes]], [[GetConnectDuration|Lua-API-0.1.0-GetConnectDuration]], [[GetLineCount|Lua-API-0.1.0-GetLineCount]]

---

*Source: `world_info.cpp` line 38*