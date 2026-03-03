# EnablePlugin

**Category:** [[Plugin Functions|Lua-API-0.0.0-dev-Plugins]]

```lua
world.EnablePlugin(pluginID, enabled)
```

Enables or disables a plugin. When disabled, a plugin's triggers, aliases,
and timers don't fire, but the plugin remains loaded. Calls the plugin's
OnPluginEnable or OnPluginDisable callback.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | GUID of the plugin |
| `enabled` | boolean | True to enable, false to disable |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eNoSuchPlugin (30030): Plugin not found

## Example

```lua
-- Disable a plugin temporarily
EnablePlugin("abc123...", false)
-- ... do something ...
EnablePlugin("abc123...", true)

```

## See Also

[[GetPluginInfo|Lua-API-0.0.0-dev-GetPluginInfo]], [[LoadPlugin|Lua-API-0.0.0-dev-LoadPlugin]]

---

*Source: `world_plugins.cpp` line 743*