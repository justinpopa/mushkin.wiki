# AddTriggerEx

**Category:** [[Trigger Functions|Lua-API-0.0.0-dev-Triggers]]

```lua
world.AddTriggerEx(name, match, response, flags, color, wildcard, sound_file, script, send_to, sequence)
```

Extended version of AddTrigger with all parameters required.
Provides explicit control over all trigger options.

Flag values: Same as AddTrigger, plus:
- eLowercaseWildcard (4096): Convert wildcards to lowercase
- eTriggerOneShot (32768): Delete after first match

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Unique trigger identifier |
| `match` | string | Pattern to match against MUD output |
| `response` | string | Text to send when triggered |
| `flags` | number | Bitwise OR of flag constants |
| `color` | number | Custom color index for matched text |
| `wildcard` | number | Wildcard number to copy to clipboard (0-10) |
| `sound_file` | string | Sound file path to play on match |
| `script` | string | Script function name to call |
| `send_to` | number | Send destination 0-14 |
| `sequence` | number | Evaluation order 0-10000 |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eTriggerAlreadyExists: Trigger with this name exists
  - eTriggerCannotBeEmpty: Match pattern is empty
  - eTriggerSequenceOutOfRange: Sequence not 0-10000
  - eTriggerSendToInvalid: Invalid send_to value
  - eBadRegularExpression: Invalid regex pattern

## Example

```lua
-- Full trigger with all options
AddTriggerEx("mob_kill", "^You killed (\\w+)$", "loot corpse",
    eEnabled + eTriggerRegularExpression, -1, 1, "kill.wav",
    "OnKill", 0, 100)

```

## See Also

[[AddTrigger|Lua-API-0.0.0-dev-AddTrigger]], [[DeleteTrigger|Lua-API-0.0.0-dev-DeleteTrigger]], [[GetTrigger|Lua-API-0.0.0-dev-GetTrigger]]

---

*Source: `world_triggers.cpp` line 1148*