# ShiftTabCompleteItem

**Category:** [[Utility Functions|Lua-API-0.3.0-Utilities]]

```lua
world.ShiftTabCompleteItem(item)
```

Adds or manages items for the Shift+Tab completion menu.
This allows plugins to add custom completions for user convenience.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `item` | string | Item to add or special command: - "<clear>": Clear all extra completion items - "<functions>": Enable showing Lua functions in menu - "<nofunctions>": Disable showing Lua functions in menu - Other: Add this as a completion item (must be valid name: starts with letter, contains only alphanumeric, underscore, hyphen, or period) |

## Returns

**number**: Error code:
  - eOK (0): Success
  - eBadParameter (30): Invalid item (empty, too long, or invalid characters)

## Example

```lua
-- Add custom completions for mob names
ShiftTabCompleteItem("goblin.warrior")
ShiftTabCompleteItem("goblin.shaman")
ShiftTabCompleteItem("orc-chief")

-- Clear and rebuild the list
ShiftTabCompleteItem("<clear>")
for _, name in ipairs(mob_names) do
    ShiftTabCompleteItem(name)
end

-- Disable function suggestions for simpler menu
ShiftTabCompleteItem("<nofunctions>")

```

## See Also

[[GetCommand|Lua-API-0.3.0-GetCommand]]

---

*Source: `world_utilities.cpp` line 2269*