# AddTrigger

**Category:** [[Trigger Functions|Lua-API-0.0.0-dev-Triggers]]

```lua
world.AddTrigger(name, match, response, flags, color, wildcard, sound_file, script, send_to, sequence)
```

Creates a new trigger that matches incoming MUD output and performs an action.
Triggers can change text colors, send commands, play sounds, or execute scripts.

Flag values (combine with bitwise OR):
- eEnabled (1): Trigger is active
- eKeepEvaluating (8): Continue checking other triggers after match
- eIgnoreAliasCase (32): Case-insensitive matching
- eOmitFromLogFile (64): Don't log matched lines
- eAliasRegularExpression (128): Use regex pattern
- eExpandVariables (512): Expand @variables in response
- eReplace (1024): Replace existing trigger with same name
- eTemporary (16384): Delete when world closes
- eAliasOmitFromOutput (65536): Don't display matched line
- eAliasOneShot (32768): Delete after first match

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Unique trigger identifier |
| `match` | string | Pattern to match against MUD output |
| `response` | string | Text to send when triggered |
| `flags` | number | Bitwise OR of flag constants |
| `color` | number | Custom color index (optional, default 0) |
| `wildcard` | number | Unused parameter for compatibility |
| `sound_file` | string | Sound file path to play (optional) |
| `script` | string | Script function name (optional) |
| `send_to` | number | Send destination 0-14 (optional, default 0) |
| `sequence` | number | Evaluation order 0-10000 (optional, default 100) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eTriggerAlreadyExists: Trigger with this name exists
  - eTriggerCannotBeEmpty: Match pattern is empty
  - eTriggerSequenceOutOfRange: Sequence not 0-10000
  - eTriggerSendToInvalid: Invalid send_to value

## Example

```lua
-- Simple trigger to highlight health warnings
AddTrigger("low_health", "You are bleeding", "", eEnabled, 0, 0, "", "", 0, 100)

```

```lua
-- Regex trigger with script callback
AddTrigger("mob_enters", "^(\\w+) arrives from", "", eEnabled + eAliasRegularExpression, 0, 0,
"", "OnMobEnters", 0, 100)

```

## See Also

[[AddTriggerEx|Lua-API-0.0.0-dev-AddTriggerEx]], [[DeleteTrigger|Lua-API-0.0.0-dev-DeleteTrigger]], [[EnableTrigger|Lua-API-0.0.0-dev-EnableTrigger]], [[GetTrigger|Lua-API-0.0.0-dev-GetTrigger]]

---

*Source: `world_triggers.cpp` line 181*