# GetCurrentValue

**Category:** [[Settings Functions|Lua-API-0.0.0-dev-Settings]]

```lua
world.GetCurrentValue(...)
```

GetCurrentValue - Get current value of any option by name

Lua signature: value = GetCurrentValue(option_name)
Unified wrapper that searches both numeric and alpha tables.
Enforces OPT_PLUGIN_CANNOT_READ on both tables.

---

*Source: `world_settings.cpp` line 1677*