# ReloadPlugin

**Category:** [[Plugin Functions|Lua-API-0.0.0-dev-Plugins]]

```lua
world.ReloadPlugin(pluginID)
```

Unloads and reloads a plugin from its original file. Useful during plugin
development to pick up code changes without restarting. The plugin's
OnPluginClose and OnPluginInstall callbacks are called.

Note: A plugin cannot reload itself.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | GUID of the plugin to reload |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchPlugin (30030): Plugin not found
  - eBadParameter (30001): Cannot reload self
  - ePluginFileNotFound (30034): Original file not found

## Example

```lua
-- Reload another plugin during development
ReloadPlugin("abc123...")

```

## See Also

[[LoadPlugin|Lua-API-0.0.0-dev-LoadPlugin]], [[UnloadPlugin|Lua-API-0.0.0-dev-UnloadPlugin]]

---

*Source: `world_plugins.cpp` line 631*