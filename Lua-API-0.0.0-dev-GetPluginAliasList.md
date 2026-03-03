# GetPluginAliasList

**Category:** [[Alias Functions|Lua-API-0.0.0-dev-Aliases]]

```lua
world.GetPluginAliasList(pluginID)
```

Returns an array of all alias names defined in a specific plugin.
Allows inspection of aliases from other plugins.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | Plugin ID (GUID format) |

## Returns

**table**: Array of alias name strings, or empty table if plugin not found

## Example

```lua
local aliases = GetPluginAliasList("abc12345-1234-1234-1234-123456789012")
for i, name in ipairs(aliases) do
    Note("Plugin alias: " .. name)
end

```

## See Also

[[GetAliasList|Lua-API-0.0.0-dev-GetAliasList]], [[GetPluginAliasInfo|Lua-API-0.0.0-dev-GetPluginAliasInfo]], [[GetPluginAliasOption|Lua-API-0.0.0-dev-GetPluginAliasOption]], [[GetPluginList|Lua-API-0.0.0-dev-GetPluginList]]

---

*Source: `world_aliases.cpp` line 594*