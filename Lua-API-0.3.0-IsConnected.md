# IsConnected

**Category:** [[Network Functions|Lua-API-0.3.0-Network]]

```lua
world.IsConnected()
```

Checks whether the client is currently connected to the MUD server.

## Returns

**boolean**: True if connected, false otherwise

## Example

```lua
if IsConnected() then
    Send("quit")
else
    Note("Not connected")
end

```

## See Also

[[Connect|Lua-API-0.3.0-Connect]], [[Disconnect|Lua-API-0.3.0-Disconnect]]

---

*Source: `world_network.cpp` line 111*