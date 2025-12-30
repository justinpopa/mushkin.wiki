# Menu

**Category:** [[Utility Functions|Lua-API-0.1.0-Utilities]]

```lua
world.Menu(items, default)
```

Displays a popup menu at the cursor position and returns the selected item.
Useful for creating context menus or option selection dialogs.

## Parameters

| Name | Type | Description |
|------|------|-------------|
| `items` | string | Pipe-separated list of menu items Special formatting: - Use "-" for a separator line - Use "!" prefix for a checkmarked item (e.g., "!Option") |
| `default` | string, optional | Item to highlight initially |

## Returns

**string**: Selected item text (trimmed), or empty string if canceled

## Example

```lua
-- Simple menu
local choice = Menu("Attack|Cast Spell|Flee|Cancel")
if choice == "Attack" then
    Send("kill mob")
elseif choice == "Cast Spell" then
    Send("cast fireball mob")
end

-- Menu with separators and checkmarks
local opts = "!Auto-attack|-|Enable triggers|Disable triggers|-|Cancel"
local selected = Menu(opts)

-- Inventory item actions
function OnItemClick(item)
    local action = Menu("Take|Wield|Drop|-|Examine")
    if action ~= "" then
        Send(action:lower() .. " " .. item)
    end
end

```

## See Also

[[WindowMenu|Lua-API-0.1.0-WindowMenu]]

---

*Source: `world_utilities.cpp` line 1974*