# GetLinesInBufferCount

**Category:** [[Information Functions|Lua-API-0.1.0-Info]]

```lua
world.GetLinesInBufferCount()
```

Gets the number of lines currently in the output scrollback buffer.
Unlike GetLineCount() which counts all lines ever received, this returns
only lines still available in memory (older lines are discarded when
the buffer limit is reached).

## Returns

**number**: Lines currently in buffer

## Example

```lua
local inBuffer = GetLinesInBufferCount()
local total = GetLineCount()
Note("Buffer: " .. inBuffer .. " of " .. total .. " total lines")

```

## See Also

[[GetLineCount|Lua-API-0.1.0-GetLineCount]], [[GetRecentLines|Lua-API-0.1.0-GetRecentLines]], [[GetLineInfo|Lua-API-0.1.0-GetLineInfo]]

---

*Source: `world_info.cpp` line 194*