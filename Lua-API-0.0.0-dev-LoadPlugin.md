# LoadPlugin

**Category:** [[Plugin Functions|Lua-API-0.0.0-dev-Plugins]]

```lua
world.LoadPlugin(filepath)
```

Loads a plugin from an XML file. The plugin's OnPluginInstall callback
will be called if the load is successful.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `filepath` | string | Path to the plugin XML file |

## Returns

**number**: Error code:
  - eOK (0): Success
  - ePluginFileNotFound (30034): File not found
  - eProblemsLoadingPlugin (30035): Parse error or other loading problem

## Example

```lua
local result = LoadPlugin("plugins/myplugin.xml")
if result == 0 then
    Note("Plugin loaded successfully")
end

```

## See Also

[[UnloadPlugin|Lua-API-0.0.0-dev-UnloadPlugin]], [[ReloadPlugin|Lua-API-0.0.0-dev-ReloadPlugin]], [[EnablePlugin|Lua-API-0.0.0-dev-EnablePlugin]]

---

*Source: `world_plugins.cpp` line 581*