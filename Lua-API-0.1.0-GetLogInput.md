# GetLogInput

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.GetLogInput()
```

Returns whether input logging is enabled.
When enabled, commands you send are written to the log file.

## Returns

**boolean**: true if input logging is enabled

## Example

```lua
if GetLogInput() then
    Note("Your commands are being logged")
end

```

## See Also

[[SetLogInput|Lua-API-0.1.0-SetLogInput]], [[GetLogOutput|Lua-API-0.1.0-GetLogOutput]], [[GetLogNotes|Lua-API-0.1.0-GetLogNotes]]

---

*Source: `world_utilities.cpp` line 2914*