# StopEvaluatingTriggers

**Category:** [[Trigger Functions|Lua-API-0.1.0-Triggers]]

```lua
world.StopEvaluatingTriggers(all_plugins)
```

Stops evaluating triggers for the current line of MUD output.
Call this from within a trigger script to prevent other triggers
from matching the same line.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `all_plugins` | boolean | If true, stops triggers in all plugins; if false/omitted, only stops triggers in the current plugin (optional) |

## Returns

**none**: No return value

## Example

```lua
-- In a trigger script, stop other triggers from matching
function OnImportantLine(name, line, wildcards)
    -- Process this line exclusively
    Note("Got important line: " .. line)
    StopEvaluatingTriggers()  -- No other triggers will match
end

```

```lua
-- Stop all plugins from evaluating triggers
StopEvaluatingTriggers(true)

```

## See Also

[[AddTrigger|Lua-API-0.1.0-AddTrigger]], [[EnableTrigger|Lua-API-0.1.0-EnableTrigger]], [[EnableTriggerGroup|Lua-API-0.1.0-EnableTriggerGroup]]

---

*Source: `world_triggers.cpp` line 966*