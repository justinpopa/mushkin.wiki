# Version

**Category:** [[Information Functions|Lua-API-0.0.0-dev-Info]]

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

`WorldName`, `WorldAddress`

---

*Source: `world_info.cpp` line 142*