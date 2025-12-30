# PushCommand

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.PushCommand()
```

Gets the current command from the input field, adds it to history,
clears the input field, and returns the command text.
Useful for capturing user input before processing it.

## Returns

**string**: The command text that was in the input field

## Example

```lua
-- Capture and process command
local cmd = PushCommand()
if cmd:sub(1,1) == "/" then
    -- Process as local command
    processLocalCommand(cmd:sub(2))
else
    Send(cmd)
end

```

## See Also

[[GetCommand|Lua-API-0.1.0-GetCommand]], [[SetCommand|Lua-API-0.1.0-SetCommand]], [[GetCommandList|Lua-API-0.1.0-GetCommandList]]

---

*Source: `world_utilities.cpp` line 3187*