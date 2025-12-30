# GetLineCount

**Category:** [[Information Functions|Lua-API-0.1.0-Info]]

```lua
world.GetLineCount()
```

Gets the total number of lines received from the MUD since connection.
This count includes all lines, even those scrolled off the buffer.

## Returns

**number**: Total lines received since connection

## Example

```lua
local lines = GetLineCount()
Note("Received " .. lines .. " lines from MUD")

```

## See Also

[[GetLinesInBufferCount|Lua-API-0.1.0-GetLinesInBufferCount]], [[GetReceivedBytes|Lua-API-0.1.0-GetReceivedBytes]], [[GetConnectDuration|Lua-API-0.1.0-GetConnectDuration]]

---

*Source: `world_info.cpp` line 17*