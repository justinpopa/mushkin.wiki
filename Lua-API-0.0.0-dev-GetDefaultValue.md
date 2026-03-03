# GetDefaultValue

**Category:** [[Settings Functions|Lua-API-0.0.0-dev-Settings]]

```lua
world.GetDefaultValue(...)
```

GetDefaultValue - Get the default value of any option by name

Lua signature: value = GetDefaultValue(option_name)
Returns the hardcoded default from the options table metadata.
Enforces OPT_PLUGIN_CANNOT_READ on both tables.

---

*Source: `world_settings.cpp` line 1721*