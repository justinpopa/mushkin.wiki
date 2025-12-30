# WorldAddress

**Category:** [[Information Functions|Lua-API-0.1.0-Info]]

```lua
world.WorldAddress()
```

Gets the MUD server address (hostname or IP address) for the current world.

## Returns

**string**: Server address (hostname or IP)

## Example

```lua
local addr = WorldAddress()
local port = WorldPort()
Note("Connected to " .. addr .. ":" .. port)

```

## See Also

[[WorldPort|Lua-API-0.1.0-WorldPort]], [[WorldName|Lua-API-0.1.0-WorldName]], [[IsConnected|Lua-API-0.1.0-IsConnected]]

---

*Source: `world_info.cpp` line 113*