# GetInternalCommandsList

**Category:** [[Command Functions|Lua-API-0.0.0-dev-Commands]]

```lua
world.GetInternalCommandsList()
```

Returns a Lua table (array) listing all command names accepted by DoCommand().
The list is in declaration order and includes alias names (e.g., both
"Pause" and "FreezeOutput" appear).

## Returns

**table**: Array of command name strings

## Example

```lua
-- Print all available internal commands
local commands = GetInternalCommandsList()
for i, name in ipairs(commands) do
    Note(i .. ": " .. name)
end

```

## See Also

[[DoCommand|Lua-API-0.0.0-dev-DoCommand]]

---

*Source: `world_commands.cpp` line 639*