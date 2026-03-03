# UnloadPlugin

**Category:** [[Plugin Functions|Lua-API-0.0.0-dev-Plugins]]

```lua
world.UnloadPlugin(pluginID)
```

Unloads and removes a plugin from memory. The plugin's OnPluginClose
callback is called before unloading.

Note: A plugin cannot unload itself.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | GUID of the plugin to unload |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchPlugin (30030): Plugin not found
  - eBadParameter (30001): Cannot unload self

## Example

```lua
-- Unload a plugin
local result = UnloadPlugin("abc123...")
if result == 0 then
    Note("Plugin unloaded")
end

```

## See Also

[[LoadPlugin|Lua-API-0.0.0-dev-LoadPlugin]], [[ReloadPlugin|Lua-API-0.0.0-dev-ReloadPlugin]]

---

*Source: `world_plugins.cpp` line 692*