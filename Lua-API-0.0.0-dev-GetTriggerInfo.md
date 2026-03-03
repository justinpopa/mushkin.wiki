# GetTriggerInfo

**Category:** [[Trigger Functions|Lua-API-0.0.0-dev-Triggers]]

```lua
world.GetTriggerInfo(name, info_type)
```

Gets specific information about a trigger using numeric info type codes.
MUSHclient-compatible function for querying individual trigger properties.

Info types:
- 1: Trigger pattern (string)
- 2: Response/send text (string)
- 3: Sound file path (string)
- 4: Script procedure name (string)
- 5: Omit from log (boolean)
- 6: Omit from output (boolean)
- 7: Keep evaluating (boolean)
- 8: Enabled (boolean)
- 9: Is regexp (boolean)
- 10: Ignore case (boolean)
- 11: Repeat on same line (boolean)
- 12: Play sound if inactive (boolean)
- 13: Expand variables (boolean)
- 14: Clipboard wildcard argument (number)
- 15: Send-to destination (number)
- 16: Sequence number (number)
- 17: Match style (number)
- 18: New style (number)
- 19: Colour index (number)
- 20: Invocation count (number)
- 21: Times matched (number)
- 22: When last matched (Unix timestamp)
- 23: Is temporary (boolean)
- 24: Is included (boolean)
- 25: Lowercase wildcard (boolean)
- 26: Group name (string)
- 27: Variable name (string)
- 28: User option (number)
- 29: Other foreground color (number)
- 30: Other background color (number)
- 31: Regexp match count (number)
- 32: Last matching string (string)
- 33: Currently executing script (boolean)
- 34: Has script (boolean)
- 35: Regexp error code (number)
- 36: One-shot (boolean)
- 37: Regexp execution time (number)
- 38: Regexp match attempts (number)
- 101-109: Wildcards 1-9 (string)
- 110: Wildcard 0 / entire match (string)

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Name of the trigger |
| `info_type` | number | Type of information to retrieve (1-38, 101-110) |

## Returns

**varies**: Requested info, or nil if trigger not found

## Example

```lua
-- Check if trigger is enabled
local enabled = GetTriggerInfo("combat", 8)
if enabled then
    Note("Combat trigger is enabled")
end

```

```lua
-- Get wildcard from last match
local target = GetTriggerInfo("mob_enters", 101)

```

## See Also

[[GetTrigger|Lua-API-0.0.0-dev-GetTrigger]], [[GetTriggerOption|Lua-API-0.0.0-dev-GetTriggerOption]], [[SetTriggerOption|Lua-API-0.0.0-dev-SetTriggerOption]]

---

*Source: `world_triggers.cpp` line 503*