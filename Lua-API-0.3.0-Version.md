# Version

**Category:** [[Information Functions|Lua-API-0.3.0-Info]]

```lua
world.Version()
```

Gets the Mushkin (MUSHclient Qt) version string.
Useful for checking compatibility or displaying in about dialogs.

## Returns

**string**: Version string (e.g., "0.1.0")

## Example

```lua
Note("Mushkin version: " .. Version())

```

## See Also

[[WorldName|Lua-API-0.3.0-WorldName]], [[WorldAddress|Lua-API-0.3.0-WorldAddress]]

---

*Source: `world_info.cpp` line 175*