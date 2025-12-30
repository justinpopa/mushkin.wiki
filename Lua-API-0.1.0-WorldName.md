# WorldName

**Category:** [[Information Functions|Lua-API-0.1.0-Info]]

```lua
world.WorldName()
```

Gets the configured name of the current world.
This is the display name set in world properties, not the server address.

## Returns

**string**: World name

## Example

```lua
Note("Playing on: " .. WorldName())

```

## See Also

[[WorldAddress|Lua-API-0.1.0-WorldAddress]], [[WorldPort|Lua-API-0.1.0-WorldPort]], [[Version|Lua-API-0.1.0-Version]]

---

*Source: `world_info.cpp` line 154*