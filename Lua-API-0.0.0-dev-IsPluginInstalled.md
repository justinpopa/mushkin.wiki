# IsPluginInstalled

**Category:** [[Plugin Functions|Lua-API-0.0.0-dev-Plugins]]

```lua
world.IsPluginInstalled(pluginID)
```

Checks whether a plugin with the given GUID is installed (regardless of
whether it's enabled or disabled).

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | Plugin GUID to check |

## Returns

**boolean**: True if plugin is installed, false otherwise

## Example

```lua
if IsPluginInstalled("abc123...") then
    CallPlugin("abc123...", "Initialize")
else
    Note("Required plugin not found!")
end

```

## See Also

[[GetPluginList|Lua-API-0.0.0-dev-GetPluginList]], [[GetPluginInfo|Lua-API-0.0.0-dev-GetPluginInfo]]

---

*Source: `world_plugins.cpp` line 357*