# GetTriggerOption

**Category:** [[Trigger Functions|Lua-API-0.0.0-dev-Triggers]]

```lua
world.GetTriggerOption(trigger_name, option_name)
```

Gets an option value for a trigger using named option strings.
More readable alternative to GetTriggerInfo's numeric codes.

Numeric options: clipboard_arg, colour_change_type, custom_colour,
lines_to_match, match_style, new_style, other_text_colour,
other_back_colour, send_to, sequence, user
Boolean options: enabled, expand_variables, ignore_case, keep_evaluating,
multi_line, omit_from_log, omit_from_output, regexp, repeat,
sound_if_inactive, lowercase_wildcard, temporary, one_shot
String options: group, match, script, sound, send, variable

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `trigger_name` | string | Name of the trigger |
| `option_name` | string | Name of the option (case-insensitive) |

## Returns

**varies**: Option value, or nil if trigger/option not found

## Example

```lua
-- Get the sequence number of a trigger
local seq = GetTriggerOption("combat", "sequence")

```

```lua
-- Check if trigger uses regexp
if GetTriggerOption("mob_enters", "regexp") then
    Note("Trigger uses regular expressions")
end

```

## See Also

[[SetTriggerOption|Lua-API-0.0.0-dev-SetTriggerOption]], [[GetTriggerInfo|Lua-API-0.0.0-dev-GetTriggerInfo]], [[GetTrigger|Lua-API-0.0.0-dev-GetTrigger]]

---

*Source: `world_triggers.cpp` line 880*