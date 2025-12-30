# Disconnect

**Category:** [[Network Functions|Lua-API-0.1.0-Network]]

```lua
world.Disconnect()
```

Disconnects from the MUD server. The OnDisconnect callback will be called
when the disconnection is complete.

## Returns

**number**: Error code:
  - eOK (0): Disconnect initiated
  - eWorldClosed (30002): Already disconnected

## Example

```lua
Disconnect()
Note("Disconnecting from server...")

```

## See Also

[[Connect|Lua-API-0.1.0-Connect]], [[IsConnected|Lua-API-0.1.0-IsConnected]]

---

*Source: `world_network.cpp` line 81*