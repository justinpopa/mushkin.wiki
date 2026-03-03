# GetPluginTriggerList

**Category:** [[Trigger Functions|Lua-API-0.0.0-dev-Triggers]]

```lua
world.GetPluginTriggerList(pluginID)
```

Returns an array of all trigger names defined in a specific plugin.
Allows inspection of triggers from other plugins.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | Plugin ID (GUID format) |

## Returns

**table**: Array of trigger name strings, or empty table if plugin not found

## Example

```lua
local triggers = GetPluginTriggerList("abc12345-1234-1234-1234-123456789012")
for i, name in ipairs(triggers) do
    Note("Plugin trigger: " .. name)
end

```

## See Also

[[GetTriggerList|Lua-API-0.0.0-dev-GetTriggerList]], [[GetPluginTriggerInfo|Lua-API-0.0.0-dev-GetPluginTriggerInfo]], [[GetPluginTriggerOption|Lua-API-0.0.0-dev-GetPluginTriggerOption]], [[GetPluginList|Lua-API-0.0.0-dev-GetPluginList]]

---

*Source: `world_triggers.cpp` line 621*