# GetPluginName

**Category:** [[Plugin Functions|Lua-API-0.1.0-Plugins]]

```lua
world.GetPluginName()
```

Returns the human-readable name of the current plugin as defined in the
plugin's XML file.

## Returns

**string**: Plugin name, or empty string if not called from a plugin

## Example

```lua
local name = GetPluginName()
Note("Running in: " .. name)

```

## See Also

[[GetPluginID|Lua-API-0.1.0-GetPluginID]], [[GetPluginInfo|Lua-API-0.1.0-GetPluginInfo]]

---

*Source: `world_plugins.cpp` line 295*