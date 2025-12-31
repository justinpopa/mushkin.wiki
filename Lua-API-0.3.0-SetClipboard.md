# SetClipboard

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.SetClipboard(text)
```

Sets the system clipboard contents to the specified text.
Replaces any existing clipboard content.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `text` | string | Text to copy to clipboard |

## Example

```lua
-- Copy MUD output to clipboard
function OnTriggerMatch(name, line, wildcards)
    SetClipboard(line)
    Note("Line copied to clipboard!")
end

-- Copy formatted data
local data = string.format("HP: %d/%d  MP: %d/%d", hp, maxhp, mp, maxmp)
SetClipboard(data)

```

## See Also

[[GetClipboard|Lua-API-0.3.0-GetClipboard]]

---

*Source: `world_utilities.cpp` line 1799*