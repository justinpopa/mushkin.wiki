# PasteCommand

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.PasteCommand(text)
```

Pastes text into the command input at the current cursor position.
Useful for inserting generated text or completions into the command line.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | Text to insert into command input |

## Returns

**string**: Text that was replaced (empty if no selection)

## Example

```lua
-- Insert target name
PasteCommand("goblin")

-- Auto-complete from history
function CompleteFromHistory(partial)
    local history = GetCommandList(100)
    for i, cmd in ipairs(history) do
        if cmd:sub(1, #partial) == partial then
            PasteCommand(cmd:sub(#partial + 1))
            break
        end
    end
end

```

## See Also

[[GetCommand|Lua-API-0.3.0-GetCommand]], [[SetCommand|Lua-API-0.3.0-SetCommand]], [[SelectCommand|Lua-API-0.3.0-SelectCommand]]

---

*Source: `world_utilities.cpp` line 2082*