# GetGlobalOptionList

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.GetGlobalOptionList()
```

Returns a list of all available global option names.
Use GetGlobalOption() to retrieve values for these options.

## Returns

**table**: Array of option name strings (1-indexed)

## Example

```lua
-- List all available global options
local options = GetGlobalOptionList()
for i, name in ipairs(options) do
    local value = GetGlobalOption(name)
    Note(name .. " = " .. tostring(value))
end

```

## See Also

[[GetGlobalOption|Lua-API-0.3.0-GetGlobalOption]]

---

*Source: `world_utilities.cpp` line 505*