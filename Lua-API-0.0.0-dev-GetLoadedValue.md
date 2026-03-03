# GetLoadedValue

**Category:** [[Settings Functions|Lua-API-0.0.0-dev-Settings]]

```lua
world.GetLoadedValue(...)
```

GetLoadedValue - Get the value of an option as it was when last loaded from disk

Lua signature: value = GetLoadedValue(option_name)
Returns the snapshot taken after XML load completed.
Enforces OPT_PLUGIN_CANNOT_READ on both tables.

---

*Source: `world_settings.cpp` line 1769*