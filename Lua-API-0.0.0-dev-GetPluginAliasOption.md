# GetPluginAliasOption

**Category:** [[Alias Functions|Lua-API-0.0.0-dev-Aliases]]

```lua
world.GetPluginAliasOption(pluginID, aliasName, optionName)
```

Gets an option value for an alias in another plugin.
Uses the same option names as GetAliasOption.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | Plugin ID (GUID format) |
| `aliasName` | string | Name of the alias in the plugin |
| `optionName` | string | Option name (see GetAliasOption for valid names) |

## Returns

**varies**: Option value, or nil if plugin/alias not found

## Example

```lua
local seq = GetPluginAliasOption(pluginID, "heal", "sequence")

```

## See Also

[[GetAliasOption|Lua-API-0.0.0-dev-GetAliasOption]], [[GetPluginAliasList|Lua-API-0.0.0-dev-GetPluginAliasList]], [[GetPluginAliasInfo|Lua-API-0.0.0-dev-GetPluginAliasInfo]]

---

*Source: `world_aliases.cpp` line 691*