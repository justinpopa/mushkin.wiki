# GetPluginTriggerOption

**Category:** [[Trigger Functions|Lua-API-0.0.0-dev-Triggers]]

```lua
world.GetPluginTriggerOption(pluginID, triggerName, optionName)
```

Gets an option value for a trigger in another plugin.
Uses the same option names as GetTriggerOption.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `pluginID` | string | Plugin ID (GUID format) |
| `triggerName` | string | Name of the trigger in the plugin |
| `optionName` | string | Option name (see GetTriggerOption for valid names) |

## Returns

**varies**: Option value, or nil if plugin/trigger not found

## Example

```lua
local seq = GetPluginTriggerOption(pluginID, "combat", "sequence")

```

## See Also

[[GetTriggerOption|Lua-API-0.0.0-dev-GetTriggerOption]], [[GetPluginTriggerList|Lua-API-0.0.0-dev-GetPluginTriggerList]], [[GetPluginTriggerInfo|Lua-API-0.0.0-dev-GetPluginTriggerInfo]]

---

*Source: `world_triggers.cpp` line 715*