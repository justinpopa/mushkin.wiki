# SendPkt

**Category:** [[Plugin Functions|Lua-API-0.3.0-Plugins]]

```lua
world.SendPkt(packet)
```

Sends raw bytes directly to the MUD server without any processing. This is
used for implementing telnet protocols like GMCP, MSDP, etc. The packet can
include null bytes and other binary data.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `packet` | string | Raw bytes to send (can include nulls) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eWorldClosed (30002): Not connected to MUD

## Example

```lua
-- Send a GMCP packet (IAC SB GMCP ... IAC SE)
local IAC, SB, SE, GMCP = 255, 250, 240, 201
local data = "Core.Hello {\"client\":\"MyClient\"}"
SendPkt(string.char(IAC, SB, GMCP) .. data .. string.char(IAC, SE))

```

## See Also

[[Send|Lua-API-0.3.0-Send]], [[Execute|Lua-API-0.3.0-Execute]]

---

*Source: `world_plugins.cpp` line 927*