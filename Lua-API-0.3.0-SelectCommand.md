# SelectCommand

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.SelectCommand()
```

Selects all text in the command input window.
The selected text can then be replaced by typing or using PasteCommand.

## Example

```lua
-- Select all and prepare for replacement
SelectCommand()
PasteCommand("new command")

-- Copy command to clipboard
SelectCommand()
local cmd = GetCommand()
SetClipboard(cmd)

```

## See Also

[[GetCommand|Lua-API-0.3.0-GetCommand]], [[SetCommand|Lua-API-0.3.0-SetCommand]], [[PasteCommand|Lua-API-0.3.0-PasteCommand]]

---

*Source: `world_utilities.cpp` line 2174*