# GetPluginAliasInfo

**Category:** [[Alias Functions|Lua-API-0.0.0-dev-Aliases]]

```lua
world.GetPluginAliasInfo(pluginID, aliasName, infoType)
```

Gets specific information about an alias in another plugin.
Uses the same info type codes as GetAliasInfo.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | Plugin ID (GUID format) |
| `aliasName` | string | Name of the alias in the plugin |
| `infoType` | number | Type of information to retrieve (see GetAliasInfo) |

## Returns

**varies**: Requested info, or nil if plugin/alias not found

## Example

```lua
-- Check if a plugin's alias is enabled
local enabled = GetPluginAliasInfo(pluginID, "combat", 6)

```

## See Also

[[GetAliasInfo|Lua-API-0.0.0-dev-GetAliasInfo]], [[GetPluginAliasList|Lua-API-0.0.0-dev-GetPluginAliasList]], [[GetPluginAliasOption|Lua-API-0.0.0-dev-GetPluginAliasOption]]

---

*Source: `world_aliases.cpp` line 633*