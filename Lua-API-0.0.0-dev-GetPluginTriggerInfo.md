# GetPluginTriggerInfo

**Category:** [[Trigger Functions|Lua-API-0.0.0-dev-Triggers]]

```lua
world.GetPluginTriggerInfo(pluginID, triggerName, infoType)
```

Gets specific information about a trigger in another plugin.
Uses the same info type codes as GetTriggerInfo.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | Plugin ID (GUID format) |
| `triggerName` | string | Name of the trigger in the plugin |
| `infoType` | number | Type of information to retrieve (see GetTriggerInfo) |

## Returns

**varies**: Requested info, or nil if plugin/trigger not found

## Example

```lua
-- Check if a plugin's trigger is enabled
local enabled = GetPluginTriggerInfo(pluginID, "combat", 8)

```

## See Also

[[GetTriggerInfo|Lua-API-0.0.0-dev-GetTriggerInfo]], [[GetPluginTriggerList|Lua-API-0.0.0-dev-GetPluginTriggerList]], [[GetPluginTriggerOption|Lua-API-0.0.0-dev-GetPluginTriggerOption]]

---

*Source: `world_triggers.cpp` line 658*