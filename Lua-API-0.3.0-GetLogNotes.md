# GetLogNotes

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.GetLogNotes()
```

Returns whether notes logging is enabled.
Notes are text from Note(), ColourNote(), etc. script functions.

## Returns

**boolean**: true if notes logging is enabled

## Example

```lua
if GetLogNotes() then
    Note("Script notes are being logged")
end

```

## See Also

[[SetLogNotes|Lua-API-0.3.0-SetLogNotes]], [[GetLogInput|Lua-API-0.3.0-GetLogInput]], [[GetLogOutput|Lua-API-0.3.0-GetLogOutput]]

---

*Source: `world_utilities.cpp` line 2966*