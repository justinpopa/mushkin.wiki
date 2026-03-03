# GetTrigger

**Category:** [[Trigger Functions|Lua-API-0.0.0-dev-Triggers]]

```lua
world.GetTrigger(name)
```

Retrieves complete details about a trigger including its pattern,
response text, flags, colors, and script. Returns multiple values.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the trigger to retrieve |

## Returns

**number, string, string, number, number, number, string, string**: Multiple values:
  1. Error code (eOK on success, eTriggerNotFound if not found)
  2. Match pattern (the regex or text pattern)
  3. Response text (what gets sent when matched)
  4. Flags (bitwise OR of trigger flags)
  5. Colour index (-1 for no change)
  6. Clipboard wildcard number
  7. Sound file path
  8. Script function name

## Example

```lua
local code, match, response, flags, color, wc, sound, script = GetTrigger("combat")
if code == eOK then
    Note("Pattern: " .. match)
    Note("Response: " .. response)
end

```

## See Also

[[AddTrigger|Lua-API-0.0.0-dev-AddTrigger]], [[GetTriggerInfo|Lua-API-0.0.0-dev-GetTriggerInfo]], [[GetTriggerOption|Lua-API-0.0.0-dev-GetTriggerOption]], [[IsTrigger|Lua-API-0.0.0-dev-IsTrigger]]

---

*Source: `world_triggers.cpp` line 406*