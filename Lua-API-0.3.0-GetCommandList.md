# GetCommandList

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.GetCommandList(count)
```

Returns a table of recent commands from history.
Commands are returned oldest to newest.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `count` | number, optional | Maximum number of commands to return. Default: 0 (all commands) |

## Returns

**table**: Array of command strings (1-indexed)

## Example

```lua
-- Get last 10 commands
local history = GetCommandList(10)
for i, cmd in ipairs(history) do
    Note(i .. ": " .. cmd)
end

-- Find last attack command
local history = GetCommandList()
for i = #history, 1, -1 do
    if history[i]:match("^attack ") then
        Note("Last attack: " .. history[i])
        break
    end
end

```

## See Also

[[DeleteCommandHistory|Lua-API-0.3.0-DeleteCommandHistory]], [[PushCommand|Lua-API-0.3.0-PushCommand]]

---

*Source: `world_utilities.cpp` line 2121*