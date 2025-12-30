# GetTriggerWildcard

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.GetTriggerWildcard(name, wildcard)
```

Returns the value of a wildcard from the last trigger match.
Wildcards are captured groups from the trigger's regex pattern.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `name` | string | Trigger name (case-insensitive) |
| `wildcard` | string | Wildcard identifier: - Numeric: "0" (full match), "1", "2", ... (capture groups) - Named: Named capture group name |

## Returns

**string|nil**: Wildcard value, or nil if trigger/wildcard not found

## Example

```lua
-- Trigger pattern: "HP: (\d+)/(\d+)"
-- Get captured values later
local current = GetTriggerWildcard("hp_trigger", "1")
local max = GetTriggerWildcard("hp_trigger", "2")
Note("HP: " .. current .. "/" .. max)

-- Get full matched text
local full = GetTriggerWildcard("hp_trigger", "0")

```

## See Also

[[GetAliasWildcard|Lua-API-0.1.0-GetAliasWildcard]], [[AddTrigger|Lua-API-0.1.0-AddTrigger]]

---

*Source: `world_utilities.cpp` line 2333*