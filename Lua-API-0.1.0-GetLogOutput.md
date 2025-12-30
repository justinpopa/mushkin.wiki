# GetLogOutput

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.GetLogOutput()
```

Returns whether MUD output logging is enabled.
When enabled, lines received from the MUD are written to the log file.

## Returns

**boolean**: true if output logging is enabled

## Example

```lua
if GetLogOutput() then
    Note("MUD output is being logged")
end

```

## See Also

[[SetLogOutput|Lua-API-0.1.0-SetLogOutput]], [[GetLogInput|Lua-API-0.1.0-GetLogInput]], [[GetLogNotes|Lua-API-0.1.0-GetLogNotes]]

---

*Source: `world_utilities.cpp` line 3012*