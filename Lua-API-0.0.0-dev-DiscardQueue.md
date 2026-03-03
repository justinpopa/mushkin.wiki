# DiscardQueue

**Category:** [[Command Functions|Lua-API-0.0.0-dev-Commands]]

```lua
world.DiscardQueue()
```

Clears all queued commands, preventing them from being sent. Use this to
cancel a queued speedwalk or command sequence when circumstances change
(e.g., entering combat, receiving an error message).

## Returns

**number**: Count of commands that were discarded from the queue

## Example

```lua
-- Cancel queued commands when combat starts
function OnCombatStart()
    local discarded = DiscardQueue()
    if discarded > 0 then
        Note("Cancelled " .. discarded .. " queued commands")
    end
end

```

## See Also

[[Queue|Lua-API-0.0.0-dev-Queue]]

---

*Source: `world_commands.cpp` line 56*