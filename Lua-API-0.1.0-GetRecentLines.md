# GetRecentLines

**Category:** [[Output Functions|Lua-API-0.1.0-Output]]

```lua
world.GetRecentLines(count)
```

Returns the most recent lines from the multiline trigger buffer as a single
string with lines joined by newlines. This is useful for multiline trigger
matching or analyzing recent MUD output.

The multiline buffer contains only lines received from the MUD (not notes
or player input). Buffer size is configurable in world settings.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `count` | number | Number of recent lines to retrieve |

## Returns

**string**: Lines joined by newlines, or empty string if buffer is empty

## Example

```lua
-- Get last 5 lines for pattern matching
local recent = GetRecentLines(5)
if string.find(recent, "combat ended") then
    print("Combat is over!")
end

```

## See Also

[[GetLineInfo|Lua-API-0.1.0-GetLineInfo]], [[GetStyleInfo|Lua-API-0.1.0-GetStyleInfo]]

---

*Source: `world_output.cpp` line 706*