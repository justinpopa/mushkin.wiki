# GetPluginID

**Category:** [[Plugin Functions|Lua-API-0.3.0-Plugins]]

```lua
world.GetPluginID()
```

Returns the GUID (unique identifier) of the current plugin. Use this to
identify your plugin when communicating with other plugins or when storing
plugin-specific data.

## Returns

**string**: Plugin GUID, or empty string if not called from a plugin

## Example

```lua
local myID = GetPluginID()
Note("This plugin's ID: " .. myID)

```

## See Also

[[GetPluginName|Lua-API-0.3.0-GetPluginName]], [[GetPluginInfo|Lua-API-0.3.0-GetPluginInfo]]

---

*Source: `world_plugins.cpp` line 263*