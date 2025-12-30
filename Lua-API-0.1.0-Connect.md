# Connect

**Category:** [[Network Functions|Lua-API-0.1.0-Network]]

```lua
world.Connect()
```

Initiates a connection to the MUD server using the world's configured
host and port. The connection is asynchronous; use OnConnect callback
or IsConnected() to check when connected.

## Returns

**number**: Error code:
  - eOK (0): Connection initiated
  - eWorldOpen (30001): Already connected

## Example

```lua
if not IsConnected() then
    Connect()
    Note("Connecting...")
end

```

## See Also

[[Disconnect|Lua-API-0.1.0-Disconnect]], [[IsConnected|Lua-API-0.1.0-IsConnected]]

---

*Source: `world_network.cpp` line 49*