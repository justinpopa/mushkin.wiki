# GetEchoInput

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.GetEchoInput()
```

Returns whether input echoing is enabled.
When enabled, commands you type are displayed in the output window.

## Returns

**boolean**: true if input echoing is enabled

## Example

```lua
if GetEchoInput() then
    Note("Input echo is ON")
end

```

## See Also

[[SetEchoInput|Lua-API-0.1.0-SetEchoInput]]

---

*Source: `world_utilities.cpp` line 2579*