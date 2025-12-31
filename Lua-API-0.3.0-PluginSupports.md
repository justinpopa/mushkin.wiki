# PluginSupports

**Category:** [[Plugin Functions|Lua-API-0.3.0-Plugins]]

```lua
world.PluginSupports(pluginID, routine)
```

Checks if a plugin has a specific function defined in its Lua environment.
Use this to check for optional callbacks before calling them with CallPlugin.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | GUID of the plugin to check |
| `routine` | string | Name of the function to look for |

## Returns

**number**: Error code:
  - eOK (0): Function exists
  - eNoSuchPlugin (30030): Plugin not found
  - eNoSuchRoutine (30032): Function not found

## Example

```lua
if PluginSupports("abc123...", "OnCustomEvent") == 0 then
    CallPlugin("abc123...", "OnCustomEvent", data)
end

```

## See Also

[[CallPlugin|Lua-API-0.3.0-CallPlugin]], [[GetPluginInfo|Lua-API-0.3.0-GetPluginInfo]]

---

*Source: `world_plugins.cpp` line 799*