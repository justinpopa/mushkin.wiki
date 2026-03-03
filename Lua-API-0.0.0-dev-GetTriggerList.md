# GetTriggerList

**Category:** [[Trigger Functions|Lua-API-0.0.0-dev-Triggers]]

```lua
world.GetTriggerList()
```

Returns an array of all trigger names defined in the current world.
Useful for iterating over all triggers or checking what triggers exist.

## Returns

**table**: Array of trigger name strings, or empty table if no triggers

## Example

```lua
local triggers = GetTriggerList()
Note("Found " .. #triggers .. " triggers:")
for i, name in ipairs(triggers) do
    Note("  " .. name)
end

```

## See Also

[[GetTrigger|Lua-API-0.0.0-dev-GetTrigger]], [[GetTriggerInfo|Lua-API-0.0.0-dev-GetTriggerInfo]], [[IsTrigger|Lua-API-0.0.0-dev-IsTrigger]], [[GetPluginTriggerList|Lua-API-0.0.0-dev-GetPluginTriggerList]]

---

*Source: `world_triggers.cpp` line 582*