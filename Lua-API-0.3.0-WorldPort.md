# WorldPort

**Category:** [[Information Functions|Lua-API-0.3.0-Info]]

```lua
world.WorldPort()
```

Gets the MUD server port number for the current world.

## Returns

**number**: Port number (typically 23 for Telnet or a custom port)

## Example

```lua
Note("Port: " .. WorldPort())

```

## See Also

[[WorldAddress|Lua-API-0.3.0-WorldAddress]], [[WorldName|Lua-API-0.3.0-WorldName]], [[IsConnected|Lua-API-0.3.0-IsConnected]]

---

*Source: `world_info.cpp` line 135*