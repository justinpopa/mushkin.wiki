# SetTriggerOption

**Category:** [[Trigger Functions|Lua-API-0.0.0-dev-Triggers]]

```lua
world.SetTriggerOption(trigger_name, option_name, value)
```

Sets an option value for a trigger using named option strings.
Changes take effect immediately for subsequent trigger matching.

Numeric options: clipboard_arg, colour_change_type, custom_colour,
lines_to_match, match_style, new_style, other_text_colour,
other_back_colour, send_to, sequence, user
Boolean options: enabled, expand_variables, ignore_case, keep_evaluating,
multi_line, omit_from_log, omit_from_output, repeat, sound_if_inactive,
lowercase_wildcard, temporary, one_shot
String options: group, match, script, sound, send, variable

Note: The "regexp" option cannot be changed after creation.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `trigger_name` | string | Name of the trigger |
| `option_name` | string | Name of the option (case-insensitive) |
| `value` | varies | New value for the option |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eTriggerNotFound: No trigger with this name
  - eTriggerCannotBeEmpty: Tried to set empty match pattern
  - eUnknownOption: Invalid option name
  - ePluginCannotSetOption: Option cannot be modified (regexp)

## Example

```lua
-- Change trigger sequence for priority
SetTriggerOption("combat", "sequence", 50)

```

```lua
-- Update the response text
SetTriggerOption("combat", "send", "flee")

```

## See Also

[[GetTriggerOption|Lua-API-0.0.0-dev-GetTriggerOption]], [[EnableTrigger|Lua-API-0.0.0-dev-EnableTrigger]], [[AddTrigger|Lua-API-0.0.0-dev-AddTrigger]]

---

*Source: `world_triggers.cpp` line 994*